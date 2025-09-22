# GitHub Actions CI CD Pipeline for Repository Synchronization

This project demonstrates how to build a CI CD pipeline using GitHub Actions to keep files synchronized across two repositories. The pipeline ensures that changes made in one repository are automatically reflected in another repository after every commit.

## Objective

The main objective is to maintain consistency between repositories without requiring manual updates. This approach is useful when the same content such as documentation or configuration needs to be shared across multiple repositories.

## Workflow Overview

The workflow runs on every push event to specific files in the main repository. The process involves:

1. Checking out the source repository.
2. Configuring Git for automation.
3. Cloning the target repository.
4. Copying updated files from the source to the target repository.
5. Committing and pushing changes to the target repository.

The workflow file is stored at:

`.github/workflows/sync-readme-to-wiki.yml`

## Requirements

- A GitHub Personal Access Token with repository permissions stored as a secret.
- A workflow file added under the `.github/workflows` folder of the source repository.
- Both repositories must be accessible using the configured token.

## Usage

1. Update the designated file in the main repository.
2. Push the changes to the repository.
3. The GitHub Actions workflow will automatically trigger and synchronize the changes to the target repository.

## Conclusion

This workflow provides an automated way to keep files in sync across multiple repositories, reducing manual effort and ensuring consistency in documentation or shared resources.
