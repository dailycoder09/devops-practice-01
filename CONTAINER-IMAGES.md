# How we make and use the container images

## The short answer

**Build the images once, in a build service, and keep them in a registry. The VMs only pull them.**
On AWS that is **CodeBuild** (builds) + **ECR** (stores). Do not build on every VM, and do not carry an 860 MB file from your Mac.

This repo already has the pieces: `buildspec.yml` (the build recipe), `deploy/aws/user-data-ecr.sh` (a VM that pulls from ECR), and the step list in [DEPLOY-AWS.md](DEPLOY-AWS.md) under "Optional, later, B". Nothing in this page was run on a real AWS account.

---

## 1. The ways to get an image onto a VM

| Way | How | Good | Bad |
|---|---|---|---|
| **Build on each VM** (`user-data.sh`, `user-data-raw.sh`) | The VM clones GitHub and runs `docker build` | No extra service. Fine for a first try | About 20 minutes per VM. Needs Maven and memory on the VM (small VMs run out). Every VM builds its own copy, so two VMs can differ. Hard to roll back |
| **Build on your Mac, upload a file** (`build-images.sh` + `user-data-s3.sh`) | Podman builds, you save one tarball, upload to S3 | VM starts fast | Podman fails behind your company proxy. 860 MB upload at about 100 KB/s is hours. The tarball sits in a public bucket. No versions |
| **CodeBuild + ECR (recommended)** | CodeBuild builds from GitHub, pushes to ECR. VMs `docker pull` | Built once, same image everywhere. Tags per commit give you rollback. Private, uses IAM, can scan for vulnerabilities. Fast VM start. ECS/Fargate and Auto Scaling use ECR the same way later | A few one-time console steps. Costs a little (ECR storage, CodeBuild minutes) |
| **GitHub Actions + ECR** | A workflow builds and pushes to ECR | Builds automatically on every push. Very common in real teams | Needs an IAM role trusted by GitHub (OIDC) and a workflow file. Good as a later step |

Why a registry is the standard: the image you tested is exactly the image you run, and every image has a name and a version.

---

## 2. Rules for good images (our setup already follows most)

- **One image per service** (five Java services and the UI). Done.
- **No photos in the image.** They come from S3 ([S3-PHOTOS-GUIDE.md](S3-PHOTOS-GUIDE.md)). Done: the UI image builds without them by default.
- **No secrets in the image.** `JWT_SECRET`, `DB_PASSWORD` and the rest are passed when the container starts. Done.
- **Multi-stage Dockerfiles** (build with Maven or Node, run on a small JRE or nginx) and **non-root user**. Done.
- **Tag by commit**, not only `latest`. `buildspec.yml` already pushes both `<first 8 characters of the commit>` and `latest`.
- **Build for `linux/amd64`** (the EC2 types t3 and m5). The CodeBuild project must be Linux x86_64, never ARM.
- **Scan on push** and **delete old images** (see step 2 below), so the registry does not grow forever.

---

## 3. Steps to follow (CodeBuild + ECR)

Region everywhere: **us-west-2**. Details and fixes for each step are in [DEPLOY-AWS.md](DEPLOY-AWS.md), "Optional, later, B".

- [ ] **1. Push everything to GitHub.** CodeBuild builds what is on GitHub, not your folder. If `buildspec.yml` is pushed but the code is old, the build says Succeeded and makes old images.
- [ ] **2. Create the six ECR repositories** (CloudShell). The name must be exactly `microshop/<service>`:
  ```bash
  for s in product-service inventory-service user-service cart-service order-service ui-app; do
    aws ecr create-repository --repository-name microshop/$s \
        --image-scanning-configuration scanOnPush=true
  done
  ```
  `scanOnPush=true` checks every pushed image for known vulnerabilities (a good habit to practice).
- [ ] **3. Create the CodeBuild project** `microshop-build`: GitHub public repo, Amazon Linux standard image, **Linux x86_64**, **Privileged ON** (Docker needs it), compute EC2 medium, buildspec `buildspec.yml`.
- [ ] **4. Let the build role push:** attach `AmazonEC2ContainerRegistryPowerUser` to the CodeBuild service role.
- [ ] **5. Start the build.** About 10 to 15 minutes. ECR then shows six repositories, each with the tags `latest` and the commit.
  Check the tag equals your commit: `git rev-parse --short=8 HEAD`.
- [ ] **6. Give the VM permission to pull:** create the role `microshop-vm-role` with `AmazonEC2ContainerRegistryReadOnly` and choose it as the **IAM instance profile** when you launch the VM.
- [ ] **7. Launch the VM with `deploy/aws/user-data-ecr.sh`.** Set `IMAGE_TAG` to the commit tag (not `latest`) so you know which version runs, and set `PHOTOS_URL` to your bucket. The VM pulls the six images (waits up to 15 minutes if the build is still running).
- [ ] **8. Check:** `docker ps` shows six containers, and the shop shows photos (the photos come from S3, not from the image).

A running VM does **not** update by itself. To roll out new code: push, build again, then launch a new VM (later, an Auto Scaling group does this for you).

**Rollback:** launch a VM with the previous commit tag in `IMAGE_TAG`. This is the big win over building on the VM.

---

## 4. Later improvements (in this order)

1. **Start the build automatically on every push** (a CodeBuild webhook, or GitHub Actions with OIDC).
2. **ECR lifecycle rule**: keep only the last 10 images per repository, so you do not pay for old ones.
3. **Pin by digest** or use immutable tags once you stop pushing `latest` (immutable tags would reject the second push of `latest`, so change `buildspec.yml` first).
4. **Smaller and faster builds:** cache Maven and npm layers in CodeBuild.
5. **Run the images on ECS Fargate** instead of VMs. The images and ECR stay the same.

---

## 5. Cleaning up

Delete the six ECR repositories (with their images), the CodeBuild project and its two IAM roles. The sandbox deletes them after about 4 hours anyway, so repeat steps 2 to 5 in every new lab session (or put them in Terraform later).
