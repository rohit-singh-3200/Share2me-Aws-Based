# Share2Me · serverless file sharing

My MCA project lets users keep files private, share them with another account or publish material to a knowledge marketplace. This repository contains the browser client and the workflow that publishes it. The AWS backend runs separately.

```mermaid
flowchart TD
    A[Browser] -->|Loads site| B[CloudFront]
    B --> C[S3 website assets]
    A -->|Sign in| D[Cognito]
    A -->|Authenticated requests| E[API Gateway]
    E --> F[Python Lambda functions]
    F --> G[DynamoDB sharing records]
    F -->|Issues presigned URLs| A
    A -->|File transfer| H[Private S3 objects]
```

## Follow an upload

1. Start at [index.html](index.html) and sign in through Cognito.
2. In [files.html](files.html), follow the upload request to `/upload-url`. The API returns a temporary destination for the file.
3. The browser transfers the object to S3. The file list and download actions call the API again. A sharing request records recipient access separately from the object.

## Preview and deploy

For a layout preview run `python -m http.server 8000 --bind 127.0.0.1` in the repository root. Open [the landing page](http://127.0.0.1:8000/). A static preview does not provision the backend.

For an independent deployment, use your own AWS account and review the following before enabling Actions.

- Create separate storage for the frontend and private user objects. Configure CloudFront for the site, Cognito callback and logout URLs, and the API authorizer.
- Implement the API routes used by the client, including file operations, sharing and marketplace operations. Configure Lambda permissions, DynamoDB and allowed origins. Replace the service URLs and client identifiers in both HTML files.
- Set the repository secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_KEY_ID`, `AWS_REGION`, `S3_BUCKET` and `CLOUDFRONT_DISTRIBUTION_ID` for the [deployment workflow](.github/workflows/deploy.yml). Use a scoped deployment identity.

**Check the target bucket first.** A push to `main` syncs the repository with `--delete` and invalidates the distribution. Use a dedicated frontend bucket. Review the intended changes with an S3 sync dry run before the first deployment. Keep user files and private configuration outside the published directory.

## Verify with two test accounts

Upload a small file as account A. Confirm B cannot see it, share it with B, then check that B can download it. Inspect the failing request in the browser if the result differs. For an API rejection check the token and authorizer. For a failed S3 transfer check URL expiry, object permissions and the bucket’s CORS rules. For stale HTML check the deployed object and CloudFront invalidation.

Remove test data afterwards. Review storage, requests, logs and data transfer when retiring the stack.

## Licence

This project is licensed under the MIT License.

## Screenshots

<img width="1903" height="1020" alt="Landing page" src="https://github.com/user-attachments/assets/e263305f-ac8c-406b-966a-a7d7ee56a09f" />

<img width="1911" height="938" alt="Sign-in" src="https://github.com/user-attachments/assets/d9fddddd-c2fd-4355-9bad-b737c796c86d" />

<img width="1868" height="939" alt="Dashboard" src="https://github.com/user-attachments/assets/4167e51f-e353-4776-a719-613c2681ddbb" />

<img width="1900" height="1074" alt="Upload" src="https://github.com/user-attachments/assets/7bd888a3-79fe-4947-9d1b-a2eb060f6ede" />

<img width="1911" height="941" alt="File manager" src="https://github.com/user-attachments/assets/5ad7810f-c3a9-462b-9ff5-8f81189ae3c1" />

<img width="1911" height="941" alt="Download" src="https://github.com/user-attachments/assets/7c827d47-dbd0-4be9-a972-dc1900d50a16" />
