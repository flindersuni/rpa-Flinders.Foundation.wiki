Login to Flinders Dashboard (Okta)

This activity will login to the Flinders Dashboard (Okta) using the username and password that is stored in the found credential.

## Arguments

| Name | Purpose | Direction | Type | Default Value |
| ---- | ------- | --------- | ---- | ------------- |
|CredentialName|The name of the Windows Credential that contains the username and password to use to login to Okta.|In|String||
|Environment|A flag indicating which Okta environment to use for the login attempt.|In|String||
|ProcessSuccessful|A flag indicating if this workflow completed successfully or not.|Out|Boolean||
|ProcessMessage|A message with information about the status of the workflow after it completes.|Out|String||
|ActiveBrowser|A reference to the browser opened as part of the login process|Out|Browser||
