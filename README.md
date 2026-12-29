# Lab 1 - Build

### Summary: Setup a CI Pipeline, including running source code tests, building the executable, building and pushing the artifact to a remote repository

### Outcome: A Deployable artifact

### Learning Objective(s):

- Configure a basic pipeline using Harness CIE

- Build and Deploy an artifact to a remote repository using Harness CIE

- Run unit tests during the process to verify that the build is successful using Harness CIE

**Steps**

1. From the left hand menu, navigate to **Projects** → **Select the project available**\
   ![](https://lh7-us.googleusercontent.com/docsz/AD_4nXfhuMykMsIHl-7FjliWssHc0uwRpdLdrnq7GkGAI0g6UBZM69F1zpQ8ZA8N_vMqjpoGFYFR_weJk7OtOGGa2bksIaS6BlktwytmuJ1THM3e8O6tDT18HYWwFyGUye8ubsrHBChI8ORrCQ88JcKWpLjQ0DsXDS0NSZrkfZ4RUQ?key=cRG2cvp_PHVW0KG2Gq6Y_A)

1) From the left hand side menu select **Pipelines**

2) Click **+ Create a Pipeline**, enter the following values, then click **Start**

| Field                                  | Value            | Notes
| -------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------ |
| Name                                   |workshop|                                                                                            |
| How do you want to setup your pipeline |Inline| This indicates that Harness (rather than Git) will be the source of truth for the pipeline |

3. From Pipeline Studio, Click **Add Stage** and select **Build** as the Stage Type

4. Enter the following values and click on **Set Up Stage**



| Input           | Value           | Notes |
| --------------- | --------------- | ----- |
| Stage Name      |Build|       |
| Clone Codebase  |Enabled|       |
| Repository Name |harnessrepo|       |

5. There are two main tabs that need configuration:\
   **Infrastructure**



| Input          | Value | Notes |
| -------------- | ----- | ----- |
| Infrastructure |Cloud|       |

**Execution**

- Select **Add Step**, then **Add Step** again, then select **Test Intelligence** from the Step Library and configure with the following



| Input                        | Value                                      | Notes                                                                                                                                             |
| ---------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                         |Run Tests With Intelligence|                                                                                                                                                   |                                   |
| Command                  |pip install pytest & cd ./python-tests| The github repo is a monorepo with application(s) and configuration in the same repo. Therefore we need to navigate to the application subfolder. |                                                                                                                 |


- After completing configuration select **Apply Changes** from the top right of the configuration popup

- Select **Add Step**, then **Use template** (In this step we will be building the binary following same config as before. To avoid duplication of efforts a template has been precreated)



| Input         | Value               | Notes |
| ------------- | ------------------- | ----- |
| Template Name |Compile Application|       |

- Select the  template and press **Use Template,** then provide a name for that template



| Input | Value   | Notes |
| ----- | ------- | ----- |
| Name  |Compile|       |

- Select **Add Step**, then **Add Step** again, then select **Build and Push an image to Docker Registry** from the Step Library and configure with the following



| Input             | Value                                               | Notes                                                                    |
| ----------------- | --------------------------------------------------- | ------------------------------------------------------------------------ |
| Name              |Push to DockerHub|
| Registry Type     |Third-Party Artifact Registry|
| Docker Connector  |gitops-workshop|                                                                          |
| Docker Repository |cassiesouza/workshop|                                                                          |
| Tags              |<+variable.username>-<+pipeline.sequenceId>| This will be the tag of the image using harness expressions              |
| Dockerfile        |/harness/frontend-app/harness-webapp/Dockerfile| This tells harness where is the Dockerfile for building the app          |
| Context           |/harness/frontend-app/harness-webapp| This tells from where to run the instructions included in the dockerfile |

1. Click **Apply Changes** to close the config dialog

6) Click **Save** and then click **Run** to execute the pipeline with the following inputs


| Input       | Value | Notes        |
| ----------- | ----- | ------------ |
| Branch Name |main| prepopulated |


# Lab 2 - DevSecOps

**Summary:** Our security team has implemented orchestration of **Fortify** and **OWASP** scans for our code in a reusable form **(templates)**. In order to improve our security posture they have also added policies to enforce us to include those templates

![](https://lh7-us.googleusercontent.com/docsz/AD_4nXcLr5TGcKRWOjVgB_sCAHHEeLPyd6EBdnkt2-mq_imTkZbQMEwJD03Q1wZyhWqHxoCNIIYWJWlRbnZrvZrvZrvZnm2fpdwTqDHXjpP0DK3TgU1gM-Ec_0iZLicWV7KpgW2FdXUCcAtraDGaEz8hI3dpWGLXkg?key=cRG2cvp_PHVW0KG2Gq6Y_A)

**Learning Objective(s):**

- Understand how governance plays a role in the path to production

- Reusable templates make developer's life easier

- DevSecOps practices can be easily achieved

**Steps**

1. In the existing pipeline, within the Build stage **before** PushToDockerhub step click on the plus icon to add a new step

2. Select use template\
   ![](https://lh7-us.googleusercontent.com/docsz/AD_4nXeC5rTVxlk7DeZeU_cINwcKo6Nf2wVW9brQ9MiCEfppJwmU-uH3QcNZ53qTxhur57KeySksoDBg9EqjhgKOgAEDKon6iNz9cFxozBe9VZssV-p77VNo6t1zPUvm6e2NOZJDKncxd9c2GM4HE-h-L4cIOl4u6Uqx_azoKchMdg?key=cRG2cvp_PHVW0KG2Gq6Y_A)

3. Select **DevX Fortify Scan** 

4. Name the step **Fortify**

5. In the existing pipeline, within the Build stage **after** PushToDockerhub step click on the plus icon to add a new step

6. Select use template

7. Select **OWASP**

8. Name the step OWASP

9. Click **Save** and then click **Run** to execute the pipeline with the following inputs



| Input       | Value | Notes |
| ----------- | ----- | ----- |
| Branch Name |main|       |

After the **Build and Push** stage is complete, go to the **Security Tests** tab to see the deduplicated, normalized and prioritized list of vulnerabilities discovered across your scanners.


# Lab 3 - Configure Gitops Application

### Summary: Configure a GitOps Application by setting up a GitOps Repository with credentials, creating a GitOps Application with proper configuration, and connecting to a GitOps Agent to enable continuous deployment using Argo CD

**Learning Objective(s):**

- Configure a GitOps Repository
- Create a GitOps Application Set
- Create a k8s gitops service
- Connect to a GitOps Agent at the account level

**Steps**

**Add a GitOps Repository**

1. In your Harness project, expand Deployments, select GitOps, and then Settings

2. Select **Repositories**

3. Select **New Repository**

4. In Specify Repository Type, select **Git**

5. Before continuing, generate a clone credential for your Harness Code repository:
   - In your project, navigate to **Code Repositories**, select **harnessrepo**, and click **Clone**
   - Click **Generate Clone Credential**, copy the generated token, and save it — you will need it in the next step

6. Enter the following repository details:

| Input              | Value          | Notes |
| ------------------ | -------------- | ----- |
| Repository Name    | workshop       |       |
| GitOps Agent       | workshop-agent | Click on **Account** to find the correct agent |
| Git Repository URL | *(your personalized Harness Code repo URL — pre-filled in your copy of this README)* | |

7. Click **Continue**

8. Under Credentials, select **Specify Credentials For Repository** and enter the following:
   - Connection Type: **HTTPS**
   - Authentication: **Username And Password**
     - Username: your Harness username (same as your project ID)
     - Password / Token: the clone credential token you generated in step 5

9. Click **Save & Continue**, then **Finish**

**Add a GitOps Application Set**

10. In the GitOps context, select **Applications** in the top right-hand corner

11. Click on **Application Set**

12. Click **+New Application Set** and enter:
    - App Set Name: *frontend-appset-\<your-username\>*
    - GitOps Agent: *workshop-agent*

13. Click **+New Service** and configure as follows:

| Input                            | Value                                                   | Notes |
| -------------------------------- | ------------------------------------------------------- | ----- |
| Name                             | frontend                                                | |
| Deployment Type                  | Kubernetes                                              | |
| **Add Release Repo Manifest**    |                                                         | |
| Release Repo Store               | Code                                                    | Select **Harness Code** |
| Manifest Identifier              | clusterconfig                                           | |
| Repository                       | harnessrepo                                             | Select from the list, then click **Apply Selected** |
| Branch                           | main                                                    | |
| File Path                        | gitops-workshop/cluster-config/<+env.name>/config.json  | |
| **Add Deployment Repo Manifest** |                                                         | |
| Deployment Repo Store            | Code                                                    | Select **Harness Code** |
| Manifest Identifier              | appset                                                  | |
| Repository                       | harnessrepo                                             | Select from the list, then click **Apply Selected** |
| Branch                           | main                                                    | |
| File Path                        | gitops-workshop/appset.yaml                             | |
| **Add Artifact Source**          |                                                         | |
| Artifact Repository Type         | Docker Registry                                         | |
| Docker Registry Connector        | gitops-workshop                                         | |
| Artifact Source Identifier       | workshop                                                | |
| Image Path                       | cassiesouza/workshop                                    | |
| Tag                              | \<+variable.username\>-\<+pipeline.sequenceId\>         | Click the Sigma icon next to the input box and choose **Expression Variable** |

14. Click **Save**

15. In Environment, select **+New Environment**, name the Environment **dev**, and select **Pre-Production**

16. Select **Save**, then **Continue**

17. In Sync Policy, select **Create-Update**, then select **Continue**

18. In Generators, no changes are required — select **Continue**

19. In Preview, open the `gitops-workshop/appset.yaml` file from your **Code Repository** (it has already been personalised for your project with the correct repository URLs and project ID). Copy the entire contents and paste them into the Preview YAML editor.

20. Once validated successfully, select **Finish**

    - *Your appset should begin cascading two applications — one for dev and one for prod. This will take a couple of minutes.*


# Lab 4 - Create PR Pipeline - Dev

### Summary: Extend your existing pipeline to take the artifact built in the CI/Build stage and deploy it to a dev environment using GitOps

**Learning Objective(s):**

- Add a Deploy stage to an existing pipeline

- Create PR pipeline flow for a dev environment

**Steps**

1. In your existing pipeline, add a Deployment stage by clicking **Add Stage** and select **Deploy** as the Stage Type

2. Enter the following values and click on **Set Up Stage**


| Input           | Value          | Notes |
| --------------- | -------------- | ----- |
| Stage Name      |Deploy to Dev|       |
| Deployment Type |Kubernetes|       |
| GitOps |Enabled|       |

**Service**

- Click **- Select -** on the service input box

- Select **frontend** service

**Environment**

The target infrastructure has been pre-created for us. The application will be deployed to a k8s cluster on the given namespace  

- Click **- Select -** on the environment input box

- Select **dev** environment

| Input | Value | Notes                                                             |
| ----- | ----- | ----------------------------------------------------------------- |
| Name  |dev| Make sure to select the environment and gitops clusters |

- Click the radio button *Deploy to all clusters*

**Execution**

- There should be three steps which are autopopulated: Update Release Repo, Merge PR, and Fetch Linked Apps

**Update Release Repo Step**
- Click on the Update Release Repo step, open Optional Configuration and input the following values under **Variables**:


| Input            | Value            | Notes |
| ---------------- | ---------------- | ----- |
| image_tag       |<+artifacts.primary.tag>|       |
| harness_service |<+service.identifier>|       |
| environment     |<+environment.identifier>|       |

**Add PR Approval Step**
- **After** the Update Release Repo and **before** the Merge PR add **Harness Approval** step according to the table  below

- Configure the Approval step as follows

| Input       | Value             | Notes |
| ----------- | ----------------- | ----- |
| Name        |PR Approval|       |
| User Groups |All Project Users|       |

**Modify Fetch Linked Apps**
- In the Fetch Linked Apps step, enable the **Filter applications per configured service/env** radio button
- Click **Apply Changes**

**Add GitOps Sync Step**
- After Fetch Linked Apps, **+Add Step**, select **GitOps Sync** and add the following values

| Input       | Value             | Notes |
| ----------- | ----------------- | ----- |
| Name        |GitOps Sync|              |

- Click **Apply Changes**
- Click **Save**

**Add GitOps Cluster to Dev Environment**

1. Expand Deployments, then go to **Environments**, click on **dev**
2. Once in the dev environment, go to **GitOps Clusters**, click **+ Select Cluster(s)**
3. Choose **Account** at the top, then select the in-cluster agent
4. Click **Apply Selected**

**Run Pipeline**

1. Navigate to Pipelines
2. Click on the **workshop** pipeline
3. Click on **Run**

# Lab 5 - Continuous Deployment - Production

### Summary: Extend your existing pipeline to deploy to a production environment using GitOps with an advanced deployment strategy

### Learning Objective(s):

- Deploy to a production environment using GitOps

- Incorporate an advanced deployment strategy such as Canary

**Steps**

**Add GitOps Cluster to Prod Environment**

1. Expand Deployments, then go to **Environments**, click on **prod**
2. Once in the prod environment, go to **GitOps Clusters**, click **+ Select Cluster(s)**
3. Choose **Account** at the top, then select the in-cluster agent
4. Click **Apply Selected**

**Configure the Prod Deploy Stage**

5. In the existing pipeline, add a Deployment stage by clicking **Add Stage**, select **Use template**, and select **Argo Rollouts - Prod Promotion**, then **Use template**

6. About your Stage

| Input           | Value          | Notes |
| --------------- | -------------- | ----- |
| Stage Name      |Deploy Prod|       |

7. Click on **Setup Stage**

8. Under **Template Inputs** configure the following settings:
   - For **Service**, select "Propogate from: [Deploy] - Service [frontend]"
   - Click **Deploy to Different Environment**
   - In **Specify Environment**, click on the sigma icon on the right, choose Fixed Value, and select **prod** from the dropdown
   - Click **Apply Selected**

9. Click **Save**
10. Click **Run** Pipeline


# Lab 6 - Governance/Policy as Code

### Summary: Create and apply policies as code in order to enable governance and promote self-service. In Lab 2 we saw how a user is impacted by policies in place, now is the time to create such policies

**Learning Objective(s):**

- Create a policy that evaluates when editing pipelines

- Create a policy that evaluates during pipeline execution

- Test policy enforcement

**Steps**
**Create a Policy to require Approvals**

1. From the secondary menu, select **Project Settings** and select **Governance Policies**

2. Click **Build a Sample Policy**

3. From the suggested list select **Pipeline - Approval**  and click on next

4. Click Next: Enforce Policy

5. Set the values according to the table  below and confirm

| Input            | Value        | Notes |
| ---------------- | ------------ | ----- |
| Trigger Event    |On Run|       |
| Failure Strategy |Error & exit|       |

**Test the Policy to require Approvals**

1. Open your pipeline

2. Try to run the pipeline and note that the failure due to lack of an approval stage

3. Open the pipeline in edit mode and **Add Stage**

4. Select Approval Stage


| Input            | Value            | Notes |
| ---------------- | ---------------- | ----- |
| Stage Name        |Prod Approval|       |
| Type of Approval |Harness Approval|       |

5. Configure the Approval step as follows

| Input       | Value             | Notes |
| ----------- | ----------------- | ----- |
| Name        |Approval|       |
| User Groups |All Project Users|       |

6. Click **Save** and note that the save succeeds without any policy failure


# Lab 7 - GitOps Policy as Code

### Summary: Extend governance into your GitOps delivery by creating and enforcing an OPA policy that prevents GitOps applications from deploying to restricted Kubernetes namespaces

**Learning Objective(s):**

- Create a custom OPA Rego policy scoped to GitOps Applications

- Enforce namespace restrictions via policy evaluation

- Test policy enforcement by attempting a deployment to a forbidden namespace

**Steps**

**Create a GitOps Namespace Restriction Policy**

1. From the secondary menu, select **Project Settings** and select **Governance Policies**

2. Click **+ New Policy**

3. Enter the policy name:

| Input | Value                            |
| ----- | -------------------------------- |
| Name  | Restrict kube-system namespace   |

4. In the policy editor, enter the following OPA Rego policy and click **Save**:

```rego
package policy

deny[msg] {
  input.application.spec.destination.namespace == "kube-system"
  msg := sprintf(
    "Deploying to the 'kube-system' namespace is not permitted. Destination: %v",
    [input.application.spec.destination.namespace]
  )
}
```

**Create a Policy Set to Enforce the Rule**

5. Click **+ New Policy Set**

6. Configure the policy set as follows:

| Input       | Value                          | Notes |
| ----------- | ------------------------------ | ----- |
| Name        | GitOps Namespace Restrictions  |       |
| Entity Type | GitOps Application             |       |
| Event       | On Save                        |       |

7. Click **+ Add Policy**, select **Restrict kube-system namespace**, and set the failure strategy to **Error & exit**

8. Click **Apply**, then **Finish**

**Test the Policy**

9. Navigate to **Deployments → GitOps → Applications**

10. Select one of your running applications (e.g., `<your-username>-dev-frontend`)

11. Click **Edit** and change the **Destination Namespace** to `kube-system`

12. Click **Save** — the save should be **blocked** with a policy violation message

13. Revert the namespace back to the original value (e.g., `<your-username>-dev`) and click **Save** again — it should succeed


# Lab 8 - Convert a Customer Pipeline to Harness

### Summary: Convert a customer's existing CI/CD pipeline into a Harness pipeline with the same build, test, security, approval, and GitOps deployment behavior as the workshop pipeline

### Outcome: A validated Harness pipeline that builds and publishes the customer's application and deploys it to a development environment, while retaining the original pipeline for comparison and rollback

### Learning Objective(s):

- Discover and map an existing pipeline before changing it

- Recreate build, test, and artifact publishing steps using Harness CI

- Migrate security scans, approvals, triggers, and deployment stages without losing existing controls

- Validate the converted pipeline against the original before cutting over

**Prerequisites**

- Complete Labs 1, 3, and 4. Complete Labs 2 and 6 if the source pipeline includes security scans or governance controls
- Access to an existing non-production customer pipeline and its execution history
- Access to the customer source repository, build instructions, container registry, deployment manifests, and a development Kubernetes namespace
- A Harness GitOps Agent that can access the development cluster
- Approval from the pipeline owner before changing triggers or deploying to production

**Steps**

**Discover the Existing Pipeline**

1. Select one customer pipeline that builds and deploys a single application. Use a development or other non-production pipeline for this lab; do not modify or disable the original pipeline

2. Open a recent successful execution and record the current behavior in the following worksheet. Use the same source commit for the later comparison

| Field | Customer value |
| ----- | -------------- |
| Source system | Jenkins / GitHub Actions / GitLab CI / Azure DevOps / other |
| Repository, branch, and commit | |
| Push, pull request, schedule, or manual triggers | |
| Test commands and working directories | |
| Build commands and working directories | |
| Dockerfile and build context | |
| Image repository and tagging convention | |
| Security scans and quality gates | |
| Deployment repository and manifest paths | |
| Environments, approvals, and deployment order | |
| Notifications and post-deployment checks | |

3. Note the order of the source steps, dependencies between jobs, required caches, generated artifacts, and any steps that must run on a specific operating system or architecture. Preserve this behavior during the initial conversion; optimize the pipeline after it produces equivalent results

**Map the Pipeline to Harness**

4. Create a one-to-one mapping before building the replacement pipeline

| Existing pipeline item | Harness equivalent |
| ---------------------- | ------------------ |
| Source checkout | Build stage codebase configuration |
| Build or test job | Build stage with **Run** or **Test Intelligence** steps |
| Credentials and tokens | Harness secrets referenced by connectors or steps |
| Reusable jobs or shared pipelines | Harness templates |
| Container build and publish | **Build and Push an image to Docker Registry** step |
| Security scans and quality gates | Security scan steps or approved organization templates |
| Manual approval | **Harness Approval** step or Approval stage |
| Deployment job | **Deploy** stage with **GitOps** enabled |
| GitOps reconciliation | **Fetch Linked Apps** and **GitOps Sync** steps |
| Push, pull request, or schedule trigger | Harness pipeline trigger |
| Pipeline policies | Harness governance policies and policy sets |

**Prepare Repositories, Connectors, and Secrets**

5. Import the customer repository into Harness Code or configure the appropriate Git connector. Verify that Harness can read the branch, Dockerfile, tests, and deployment files recorded in the worksheet

6. Create or identify connectors for the customer container registry and GitOps repositories. Confirm that the GitOps Agent can reach the customer development cluster

7. Recreate required credentials as Harness secrets using the same scope and least-privilege access as the source pipeline. Do not paste credentials into commands, pipeline variables, logs, or YAML

**Create the Harness Build Pipeline**

8. From **Pipelines**, click **+ Create a Pipeline** and enter the following values

| Field | Value |
| ----- | ----- |
| Name | customer-pipeline-migration |
| How do you want to setup your pipeline | Inline |

9. Click **Start**, add a **Build** stage, and configure it as follows

| Input | Value |
| ----- | ----- |
| Stage Name | Build and Test |
| Clone Codebase | Enabled |
| Repository Name | The customer repository |
| Infrastructure | Cloud or the customer-supported build infrastructure |

10. In **Execution**, recreate the source build and test commands in their original order and working directories. Add a **Run** step named **Run Unit Tests** for the customer test command, followed by either a **Run** step named **Compile Application** or the equivalent approved build template. For supported projects, Test Intelligence can replace the test step after the initial migration is validated

11. Add a **Build and Push an image to Docker Registry** step after the tests and compilation succeed

| Input | Value |
| ----- | ----- |
| Name | Build and Push Customer Image |
| Registry Type | The customer registry type |
| Docker Connector | The customer registry connector |
| Docker Repository | The customer image repository |
| Tags | `<+pipeline.sequenceId>` or the source pipeline's equivalent unique tag |
| Dockerfile | Path to the customer Dockerfile |
| Context | Path to the customer build context |

12. Click **Save**, then run the pipeline against the branch and commit recorded in the worksheet. Confirm that the expected tests run and that the registry contains the new image with the expected tag before adding deployment stages

**Recreate Security and Governance Controls**

13. Add the customer's security scans at the same points in the workflow and preserve their original failure behavior. Use approved organization templates where available instead of creating a second version of an existing scanner configuration

14. Recreate required approval steps, policies, and policy sets from the source pipeline. The converted pipeline must not bypass a scan, quality gate, approval, or policy that was required by the original

**Configure the Customer GitOps Application**

15. Repeat the GitOps configuration from Lab 3 using a new customer service and application rather than changing the workshop `frontend` service

| Input | Value |
| ----- | ----- |
| Service Name | customer-frontend or the customer service name |
| Deployment Type | Kubernetes |
| GitOps Agent | An agent with access to the customer development cluster |
| Release Repo Manifest | The customer release repository and environment configuration path |
| Deployment Repo Manifest | The customer deployment repository and manifest or ApplicationSet path |
| Artifact Repository Type | Docker Registry |
| Docker Registry Connector | The customer registry connector |
| Image Path | The customer image repository |
| Tag | The unique tag configured in the build step |
| Environment | The customer development environment |

16. Add the development GitOps cluster to the selected environment. Verify that the application can read the customer manifests and reaches **Healthy** and **Synced** before connecting it to the new pipeline

**Add the Development Deployment Stage**

17. In `customer-pipeline-migration`, add a **Deploy** stage named **Deploy to Dev**, select **Kubernetes**, and enable **GitOps**. Select the customer service, development environment, and development GitOps clusters

18. In the **Update Release Repo** step, open **Optional Configuration** and set the following variables

| Input | Value |
| ----- | ----- |
| image_tag | `<+artifacts.primary.tag>` |
| harness_service | `<+service.identifier>` |
| environment | `<+environment.identifier>` |

19. Preserve the source pipeline's approval behavior by adding a **Harness Approval** step at the equivalent point. Keep **Update Release Repo**, **Merge PR**, and **Fetch Linked Apps** in the GitOps flow, enable **Filter applications per configured service/env**, and add a **GitOps Sync** step after **Fetch Linked Apps**

20. Click **Save** and run the pipeline using the same source commit used for the build validation. Inspect the release repository pull request before approving its merge, then confirm that the correct image tag is written and deployed

**Validate Parity and Cut Over**

21. Compare the Harness execution with the original pipeline execution. Every applicable item must pass before cutover

- [ ] The same source commit was built
- [ ] Equivalent tests ran and passed with the same required reports
- [ ] The expected image repository and unique tag were produced
- [ ] Required security scans, quality gates, and policies ran with equivalent results
- [ ] No credentials appeared in pipeline variables, logs, or committed YAML
- [ ] The release pull request contained only the expected manifest and image-tag changes
- [ ] The GitOps application became **Healthy** and **Synced** with the new image
- [ ] Application health checks and the customer's post-deployment checks passed

22. Create Harness triggers that match the source push, pull request, schedule, or manual behavior. Keep deployment triggers disabled until parity has been reviewed, and prevent the old and new pipelines from deploying to the same environment concurrently

23. After development parity is approved, repeat Lab 5 to add the customer production environment and deployment strategy. Retain the customer's production approval and rollback process; do not perform a production cutover without explicit owner approval

24. For cutover, enable the approved Harness trigger first, verify one successful execution, and then disable the corresponding trigger in the source system. Monitor the deployment and application health. To roll back the migration, disable the new Harness trigger, re-enable the original trigger, and use the customer's established application rollback procedure
