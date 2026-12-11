<!-- markdownlint-disable -->

# Hardening Report: google-github-actions--deploy-gke/v0.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google-github-actions--deploy-gke/v0.0.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index c08352b..6513916 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -1,4 +1,4 @@
-#!/bin/sh -l
+#!/bin/bash -l
 
 # Copyright 2024 Google LLC
 #
@@ -25,30 +25,32 @@ namespace="${6}"
 expose_port="${7}"
 k8s_manifests="${8}"
 
-gke_deploy_command="gke-deploy run -i ${image} -a ${app_name} -l ${location} -c ${cluster_name} -p ${project_id}"
-
 # Ensure all required variables are provided by workflow users.
 if [ -z "${image}" ] || [ -z "${app_name}" ] || [ -z "${location}" ] || [ -z "${cluster_name}" ] || [ -z "${project_id}" ]; then
   echo "Error: Required variables (image, app_name, location, cluster_name, project_id) are not set."
   exit 1
 fi
 
+# Build the command as an array so each argument stays a separate, properly
+# quoted word — preventing word-splitting and shell metacharacter injection.
+gke_deploy_command=(gke-deploy run -i "${image}" -a "${app_name}" -l "${location}" -c "${cluster_name}" -p "${project_id}")
+
 # Add namespace if the input is apparent.
 if [ -n "${namespace}" ]; then
-  gke_deploy_command="${gke_deploy_command} -n ${namespace}"
+  gke_deploy_command+=(-n "${namespace}")
 fi
 
 # Add expose port if the input is apparent.
 if [ -n "${expose_port}" ]; then
-  gke_deploy_command="${gke_deploy_command} -x ${expose_port}"
+  gke_deploy_command+=(-x "${expose_port}")
 fi
 
 # Add k8s manifests file(s) if the input is apparent.
 if [ -n "${k8s_manifests}" ]; then
-  gke_deploy_command="${gke_deploy_command} -f ${k8s_manifests}"
+  gke_deploy_command+=(-f "${k8s_manifests}")
 fi
 
 # Utilize Google APIs user agent for metrics with the following unique identifier:
 export GOOGLE_APIS_USER_AGENT="google-github-action:deploy-gke/${gha_version}"
 
-${gke_deploy_command}
+"${gke_deploy_command[@]}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Re-applied the earlier fix in entrypoint.sh. The script used to build the gke-deploy command as one string and run it unquoted, which split the inputs into extra arguments. It now builds the command with POSIX `set --` and runs it as "$@", so each input stays a single quoted argument. The previous harden did the same thing with a bash array and switched the shebang to #!/bin/bash; I kept the original #!/bin/sh -l instead, because I couldn't check that the gke-deploy base image includes bash. As before, the namespace (-n), expose port (-x) and manifests (-f) flags are only added when their input is non-empty. k8s_manifests stays a single path argument, as in the previous fix. Nothing was run or tested.

