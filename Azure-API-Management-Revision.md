# Azure API Management: Revisions and Versions

## Introduction

Azure API Management (APIM) allows you to manage and publish APIs to developers securely and at scale. Understanding revisions and versions in APIM is crucial for managing changes and maintaining compatibility across API releases.

## Revisions

### What are Revisions?

Revisions allow you to safely make non-breaking changes to your API. Developers who consume the API can be given details about the changes. Revisions can safely be tested before being activated for your consumers. Revisions also allow you to rollback changes. Each revision is a snapshot of the API configuration at a specific point in time. Revisions are useful for maintaining different stages of API development, such as testing, staging, and production.

### Managing Revisions

#### GUI (Azure Portal)

1. **Navigate to API Management Service**: 
   - Log in to the [Azure Portal](https://portal.azure.com).
   - Search for and select your API Management service instance.

2. **Select API and Revision**:
   - Go to **APIs** in the left-hand menu.
   - Select the API you want to manage.
   
3. **Create a Revision**:
   - Go to the **revision** tab and "Click on **Add revision**.
   - Enter a descriptive name for the revision (e.g., `v1-beta`, `v2-staging`).
   - Configure the API settings specific to this revision.
   - Save the changes.

4. **Publish the Revision**:
   - Once configured, go to the **Revisions** tab.
   - Click **Make current** next to the revision you want to make available to consumers.

#### GitHub Actions for Revision Management

- **Manage API Version Workflow**:
  - A GitHub Actions workflow (`manage-api-version.yml`) is set up to automate revision management tasks.

    ```
    name: Manage APIM Revisions

    on:
    workflow_dispatch:
        inputs:
        action:
            description: 'Choose the action to perform: "create" for creating a new revision, "activate" for setting a revision as current, "delete" for deleting a revision'
            required: true
            default: 'create'
            options:
            - create
            - activate
            - delete

    jobs:
    create-revision:
        if: ${{ github.event.inputs.action == 'create' }}
        runs-on: ubuntu-latest

        steps:
        - name:  Start the job
        run: echo "Starting the create revision job"

        - name: Checkout code
        uses: actions/checkout@v2

        - name: Install yq
        run: |
            sudo wget https://github.com/mikefarah/yq/releases/download/v4.16.1/yq_linux_amd64 -O /usr/bin/yq
            sudo chmod +x /usr/bin/yq

        - name: Set environment variables for create action
        run: |
            for var in $(yq eval 'keys | .[]' src/revisionconfig/create.yaml); do
            value=$(yq eval ".${var}" src/revisionconfig/create.yaml)
            echo "${var}=${value}" >> $GITHUB_ENV
            done
        - name: Log in with Azure
        uses: azure/login@v2
        with:
            creds: '${{ secrets.AZURE_CREDENTIALS }}'

        - name: Set up Azure CLI
        uses: azure/CLI@v2
        with:
            azcliversion: latest
            inlineScript: |
                az account show

        - name: Check if revision to create exists
        run: |
            if [[ -z "${{ env.RESOURCE_GROUP }}" || -z "${{ env.APIM_NAME }}" || -z "${{ env.API_ID }}" || -z "${{ env.NEW_REVISION_NUMBER }}" ]]; then
            echo "One or more required environment variables are missing."
            exit 1
            fi
            revision_exists=$(az apim api revision list --resource-group ${{ env.RESOURCE_GROUP }} --service-name ${{ env.APIM_NAME }} --api-id ${{ env.API_ID }} --query "[?apiRevision=='${{ env.NEW_REVISION_NUMBER }}'].apiRevision" --output tsv)
            if [[ -z $revision_exists ]]; then
            az apim api revision create --resource-group ${{ env.RESOURCE_GROUP }} --service-name ${{ env.APIM_NAME }} --api-id ${{ env.API_ID }} --api-revision ${{ env.NEW_REVISION_NUMBER }} --api-revision-description "${{ env.REVISION_DESCRIPTION }}"
            echo "Revision ${{ env.NEW_REVISION_NUMBER }} created successfully."
            else
            echo "The revision ${{ env.NEW_REVISION_NUMBER }} already exists and will not be created."
            fi
        - name: End the job
        run: echo "Ending the create revision job"

    activate-revision:
        if: ${{ github.event.inputs.action == 'activate' }}
        runs-on: ubuntu-latest

        steps:
        - name:  Start the job
        run: echo "Starting the activate revision job"

        - name: Checkout code
        uses: actions/checkout@v2
        
        - name: Print a message
        run: echo "Hello, There is no command availble to make the revision active through cli. please use Azure Portal to activate the revision."
        

    delete-revision:
        if: ${{ github.event.inputs.action == 'delete' }}
        runs-on: ubuntu-latest

        steps:
        - name:  Start the job
            run: echo "Starting the delete revision job"

        - name: Checkout repository
            uses: actions/checkout@v2
            
        - uses: azure/login@v2
            with:
            creds: ${{ secrets.AZURE_CREDENTIALS }}
            enable-AzPSSession: true
    
        - name: Set up Azure CLI
            uses: azure/CLI@v2
            with:
            azcliversion: latest
            inlineScript: |
                az account show
            
        - name: Install yq
            run: |
            sudo wget https://github.com/mikefarah/yq/releases/download/v4.16.1/yq_linux_amd64 -O /usr/bin/yq
            sudo chmod +x /usr/bin/yq
    
        - name: Load variables from YAML
            id: load-variables
            run: |
            variables=$(cat src/revisionconfig/delete.yaml)

            echo "resourceGroupName=$(echo "$variables" | yq eval '.resourceGroupName' -)" >> $GITHUB_ENV

            echo "serviceName=$(echo "$variables" | yq eval '.serviceName' -)" >> $GITHUB_ENV

            echo "ApiId=$(echo "$variables" | yq eval '.ApiId' -)" >> $GITHUB_ENV

            echo "Revision_to_delete=$(echo "$variables" | yq eval '.REVISION_TO_DELETE' -)" >> $GITHUB_ENV
            
        - name: Azure PowerShell script
            env:
            resourceGroupName: ${{ env.resourceGroupName }}
            serviceName: ${{ env.serviceName }}
            uses: azure/powershell@v2
            with:
            azPSVersion: "latest"
            inlineScript: |
                Write-Output "API version to delete is  '${{ env.Revision_to_delete }}'"

                $apimContext = New-AzApiManagementContext -ResourceGroupName '${{ env.resourceGroupName }}' -ServiceName '${{ env.serviceName }}'
                
                $apiRevisionExists = Get-AzApiManagementApiRevision -Context $apimContext -ApiId '${{ env.ApiId }}' -ApiRevision '${{ env.Revision_to_delete }}' -ErrorAction SilentlyContinue

                if ($apiRevisionExists) {
                # Get the current API revision

                $currentApiRevision = Get-AzApiManagementApi -Context $apimContext -ApiId '${{ env.ApiId }}' | Select-Object -ExpandProperty ApiRevision

                if ($currentApiRevision -ne '${{ env.Revision_to_delete }}') {
                    # Remove the specified API revision
                    Remove-AzApiManagementApiRevision -Context $apimContext -ApiId '${{ env.ApiId }}' -ApiRevision '${{ env.Revision_to_delete }}'
    
                    Write-Output "API revision '${{ env.Revision_to_delete }}' removed successfully."

                } else {
                    Write-Output "Cannot remove the current API revision '${{ env.Revision_to_delete }}'."
                }
                } else {
                    Write-Output "API revision '${{ env.Revision_to_delete }}' does not exist."
                }
        - name: End the job
            run: echo "Ending the delete revision job"
        
        

    ```
  - This workflow includes three steps: `create`, `delete`, and `activate`.
    ```
    create -> create a new revision
    delete -> Delete an existing revision
    active -> This is not available through GitHub action. please use GUI
    ```
  - developers modify variables (`create.yaml`, `delete.yaml`, `activate.yaml`) under revisionconfig based on use cases, submit pull requests.
    ```
    - src
     - revisionconfig
      - create.yaml
      - delete.yaml
      - activate.yaml
    ```
  - Admins review and approve PRs. Once approved, you can trigger the job manually for execution.

  - Make sure that you modify the variable accordingly. When you delete a Revision, make sure that the version is not current. discuss internally before deleting any revision.
 
### Best Practices

- Use descriptive names for revisions to easily identify their purpose and stage (e.g., `v1-beta`, `v2-staging`).
  
- Document changes and reasons for creating new revisions to track modifications effectively.

### Versions

### What are Versions?

Versions of APIs are differentiated by a version identifier (e.g. v1, v2, etc.) through a versioning scheme such as a version path in the URL, a header, or a query string. Multiple versions can and may often be active at the same time to provide continued service, while breaking changes may be introduced in newer versions. 

### Managing Versions

#### GUI (Azure Portal)

1. **Navigate to API and Versions**:
   - Go to **APIs** in your API Management service instance.
   - Select the API you want to version.

2. **Create a Version**:
   - Click on **Add version**.
   - Specify a version number (e.g., `v1`, `v2`).
   - Configure the API settings specific to this version.
   - Save the changes.

3. **Deprecate Versions**:
   - Once newer versions are established, go to the **Versions** tab.
   - Select the older version and mark it as deprecated to notify consumers.

#### GitHub Actions for Version Management

 ```TBD```

### Best Practices

- Use descriptive names and clear documentation for revisions and versions to facilitate understanding and adoption.
  
- Implement versioning and revisioning strategies early in API design to maintain consistency and ease of management.

## Conclusion

Understanding and effectively managing revisions and versions in Azure API Management are essential for maintaining API lifecycle management, ensuring scalability, and meeting consumer needs. By utilizing revisions for iterative changes and versions for managing API evolution, you can streamline development, enhance consumer experience, and maintain API integrity over time.