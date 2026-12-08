# Product photos in S3: step by step

Follow this page top to bottom. Tick the boxes as you go. Region everywhere: **us-west-2 (Oregon)**.

Short version: you put 732 photos in one S3 bucket, you give the shop the bucket's address (`PHOTOS_URL`), and the product service stores one web address per photo in the database. The browser then loads each photo straight from S3.

More background and fixes are in [DEPLOY-AWS.md](DEPLOY-AWS.md) (Step 1c) and [AWS-RUNBOOK.md](AWS-RUNBOOK.md).

> **Status:** written from the repo and the existing guides. The AWS steps were not run by the person who wrote this page. If a step fails, use the table in section 9.

---

## 1. What goes where

Source on your Mac (these files are in git):

```
ui-app/public/photos/
├── ATTRIBUTION.csv                  <- licence list, stays in git, do NOT upload
└── products/
    ├── automotive/
    ├── beauty-and-personal-care/
    ├── books/
    ├── clothing/
    ├── electronics/
    │   ├── webcam/
    │   │   ├── 1.jpg
    │   │   ├── 2.jpg   ... up to 4.jpg
    ├── furniture/
    ├── groceries/
    ├── handwritten/
    │   ├── iphone-15-pro/ (1.jpg ... 4.jpg)
    │   └── ...
    ├── home-appliances/
    ├── sports-and-outdoors/
    └── toys-and-games/
```

Target in the bucket: the **same `products/` folder at the very top (the root) of the bucket**:

```
s3://YOUR-BUCKET/products/electronics/webcam/1.jpg
s3://YOUR-BUCKET/products/handwritten/iphone-15-pro/1.jpg
```

Numbers to expect: **11 category folders, 732 `.jpg` files, about 56 MB**.

How the address is built (this is what the database migration `V5__real_product_photos.sql` does):

```
<PHOTOS_URL> + /products/ + <category>/<product type> + / + <number> + .jpg

https://YOUR-BUCKET.s3.us-west-2.amazonaws.com/products/electronics/webcam/1.jpg
```

Three rules that cause most of the problems:

| Rule | Right | Wrong |
|---|---|---|
| `products/` sits at the top of the bucket | `s3://B/products/books/...` | `s3://B/photos/products/books/...` |
| `PHOTOS_URL` has no slash and no folder at the end | `https://B.s3.us-west-2.amazonaws.com` | `https://B.s3.us-west-2.amazonaws.com/products/` |
| File names are numbers with `.jpg` | `1.jpg` | `1.JPG`, `photo1.jpeg` |

---

## 2. Before you start

- [ ] The photos are in git and pushed to GitHub (the repo is public). CloudShell downloads them from there, which is much faster than uploading from your Mac.
- [ ] On your Mac, check the count (expected 732):
  ```bash
  cd "/Users/shaikhjalil/Documents/Devops learning/Aws-project"
  find ui-app/public/photos/products -name '*.jpg' | wc -l
  ```
- [ ] Choose a bucket name. It must be unique in the world, lower case, no spaces. Example: `microshop-photos-yourname-0001`.

---

## 3. Create the bucket

Console: **S3 > Create bucket**

- [ ] Bucket name: your name from section 2
- [ ] Region: **US West (Oregon) us-west-2**
- [ ] Object Ownership: **ACLs disabled** (default)
- [ ] **Block all public access: untick it**, and tick the box that says you understand (the photos are meant to be public)
- [ ] Versioning: off. Encryption: leave the default.
- [ ] **Create bucket**

If the console will not let you untick it, the sandbox blocks public buckets for the whole account. Go to section 10 (private bucket with CloudFront).

---

## 4. Allow public read for the photos only

Bucket > **Permissions > Bucket policy > Edit**. Paste this, replace `BUCKET` with your bucket name (twice if you copy the next policy), **Save**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadProductPhotos",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::BUCKET/products/*"
  }]
}
```

- [ ] Saved with no red error

Only `products/*` is public. Anything else in the bucket stays private.

---

## 5. Upload the photos (CloudShell, the fast way)

Open **CloudShell** (the `>_` icon at the top of the console) and make sure the region shown is **us-west-2**.

```bash
B=YOUR-BUCKET            # your bucket name
git clone --depth 1 https://github.com/dailycoder09/devops-practice-01.git
ls devops-practice-01/ui-app/public/photos | head -3    # must show: products (and ATTRIBUTION.csv)
aws s3 sync devops-practice-01/ui-app/public/photos/ s3://$B/ \
    --exclude ATTRIBUTION.csv --cache-control "public,max-age=604800"
rm -rf devops-practice-01
```

- [ ] The `ls` showed `products`. If not, the photos were never pushed to GitHub: push first.
- [ ] The sync finished with no `fatal` or `AccessDenied` line.

Why CloudShell: it runs inside AWS. Uploading 56 MB from your own computer can be very slow (it was about 100 KB/s for the big image file).

What the sync does: it copies `products/...` to the bucket root, so the path becomes `s3://B/products/...`. `--cache-control` tells browsers to keep each photo for 7 days.

No CloudShell? In the console, open your bucket, **Upload > Add folder**, and choose the `products` folder, at the **top level** of the bucket (not inside another folder).

---

## 6. Check the upload

Still in CloudShell:

```bash
aws s3 ls s3://$B/products/ --recursive | grep -c '\.jpg$'      # must print 732
aws s3 ls s3://$B/                                              # must list only:  PRE products/
aws s3 ls s3://$B/products/                                     # must list 11 category folders
```

- [ ] 732
- [ ] Only `products/` at the top
- [ ] 11 category folders

Wrong folder (for example `images/photos/products/`)? Move the files inside the bucket, it costs no upload time:

```bash
WRONG=images/photos/products
aws s3 mv s3://$B/$WRONG/ s3://$B/products/ --recursive --dryrun | head -3    # rehearsal, only prints
aws s3 mv s3://$B/$WRONG/ s3://$B/products/ --recursive --quiet               # the real move
```

---

## 7. Check that it is public

From CloudShell or your Mac:

```bash
curl -sI "https://$B.s3.us-west-2.amazonaws.com/products/handwritten/iphone-15-pro/1.jpg" | head -3
```

- [ ] `HTTP/1.1 200 OK` and `Content-Type: image/jpeg`

Or open the same address in a browser: you see a photo.

| You get | Meaning |
|---|---|
| `403` | Block public access is still on, or the policy is not saved (sections 3 and 4) |
| `404` | The file is not at `products/handwritten/iphone-15-pro/1.jpg` (section 6) |
| `301` or redirect | The address has the wrong region or bucket name |

---

## 8. Point the shop at the bucket

The address you use is:

```
PHOTOS_URL = https://YOUR-BUCKET.s3.us-west-2.amazonaws.com
```

No slash at the end, no folder.

### 8a. New database (a fresh RDS, first start)

- [ ] In the copy of the user data you paste into the EC2 console (never in the file on GitHub), set `PHOTOS_URL="https://YOUR-BUCKET.s3.us-west-2.amazonaws.com"`.
- [ ] Launch the VM. On its first start the product service writes the S3 address of every photo into the database.

### 8b. Database that already exists

`PHOTOS_URL` is only used when the product database is first created. For an existing database, run this **once**, from a VM with `psql` (`sudo dnf install -y postgresql15`), with your endpoint and password:

```bash
B=https://YOUR-BUCKET.s3.us-west-2.amazonaws.com
PGPASSWORD='<password>' psql "host=<rds-endpoint> dbname=microshop user=microshop sslmode=require" <<EOF
UPDATE product_svc.product_images SET url = '$B' || substring(url from 8) WHERE url LIKE '/photos/%';
UPDATE product_svc.products SET image_url = '$B' || substring(image_url from 8) WHERE image_url LIKE '/photos/%';
EOF
```

It only changes addresses that start with `/photos/`, so running it twice is safe. No restart is needed.

Go back to the local photos (undo):

```sql
UPDATE product_svc.product_images SET url = '/photos' || substring(url from LENGTH('<B>') + 1) WHERE url LIKE '<B>/%';
-- and the same for product_svc.products with the column image_url
```

---

## 9. Check it in the shop

```bash
curl -s 'http://YOUR-ALB-DNS/api/products?size=1' | grep -o '"imageUrl":"[^"]*"'
```

- [ ] The address starts with `https://YOUR-BUCKET.s3.us-west-2.amazonaws.com/products/`
- [ ] Open the shop in a browser: product cards show photos, not grey boxes with initials
- [ ] Browser developer tools > Network > filter "Img": the requests go to `s3.us-west-2.amazonaws.com` and return `200`

If something is wrong:

| What you see | Likely cause | Fix |
|---|---|---|
| Initials instead of photos | The address is not `http(s)://` or not reachable (the UI hides bad addresses and shows initials) | Run the `curl` above and open the address it prints |
| `403` on one address | Policy or Block public access | Sections 3 and 4 |
| `404` on one address | The file is at another path | Section 6 |
| The API still shows `/photos/...` | The database is old, or `PHOTOS_URL` was empty on first start | Section 8b |
| Photos of the wrong product | Some sample photos never matched their product (known data problem, not S3) | Replace the file, with a new number (see section 11) |
| `AccessDenied` on the upload | Your sandbox role cannot write to S3 | Try another account/role, or use the console upload |

---

## 10. Optional later: private bucket behind CloudFront

A public bucket is fine for practice. A better design: keep the bucket **private** and let **CloudFront** read it with Origin Access Control (the same pattern as your CloudFront lab 1). Then the address becomes `https://<id>.cloudfront.net` (or your own domain), you get caching and HTTPS, and nothing in S3 is public.

If you do this, `PHOTOS_URL` becomes the CloudFront address, and section 8b changes the addresses once more. See `cloudfront-lab/guide/lab-1-private-bucket-oac.md`.

---

## 11. Adding or replacing a photo later

1. Name it `<number>.jpg` and put it at `products/<category>/<product type>/<number>.jpg`.
2. Upload it: `aws s3 cp 5.jpg s3://$B/products/electronics/webcam/5.jpg --cache-control "public,max-age=604800"`
3. The shop only knows about it if the database has its address. Today, the database addresses are written once by the migration, so a new number needs a row in `product_images` too.
4. To **replace** a photo, upload it under a **new number** and update that row. Browsers keep the old file for 7 days, so the same name can show the old photo for a week.

Admin upload from the shop (the browser uploads straight to S3 through a presigned URL) is a possible next step. It does not exist yet.

---

## 12. Tear down

The sandbox deletes the bucket after about 4 hours. To delete it yourself:

```bash
aws s3 rm s3://$B --recursive
aws s3 rb s3://$B
```

Every new sandbox: start again at section 3.

---

## Quick check list

- [ ] Bucket in us-west-2, public access allowed
- [ ] Policy allows `s3:GetObject` on `products/*` only
- [ ] `aws s3 sync ... --exclude ATTRIBUTION.csv` done from CloudShell
- [ ] 732 `.jpg` under `products/`, nothing else at the top
- [ ] `curl -sI` on one photo returns `200`
- [ ] `PHOTOS_URL` set (new database) or the `UPDATE` run once (existing database)
- [ ] The shop shows photos
