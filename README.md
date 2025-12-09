# Template for onboarding/interview projects

The provided template performs a scan on the source code of the repositories in which it is used.\
The purpose is for it to be used to automate the task of creating new projects in CxOne and associating the necessary users and groups to the projects.

## Requirements

The project requires a valid API key to be added as a secret to the repository, under the name `CX_API_KEY`.\
Ref: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets

## Usage

The template must be added to the repository under `.github/workflows/checkmarx.yml`.\
To use the template, you must access the `Actions` tab in your Github repository, and on the left hand side select the Checkmarx Scan option.\
Then, you need to provide parameters to run the scans. If not provided, the parameters have default values, except for the `groups` parameter, which are not added if not provided.

#### Parameters:
- project_username: Username of the user to associate with the project (Default: `Cx`).
- project_groups: Groups to add to the scanned project.
- scan_types: Scan types to perform (Default: `sast`).

Note: The user and groups must be created beforehand in CxOne.
