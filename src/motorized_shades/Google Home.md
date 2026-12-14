# Configure Google Home Commands

## Set up a Google Home Developer Project

Start at the [Google Home Developer](https://console.home.google.com/projects) dashboard to create a new project.

<img src='./software/google_home_dev.png' alt='Home Dev' width='600'>

### Cloud-to-Cloud Integration

Add a cloud-to-cloud integration to the project and work through the develop and setup stages. You can leave this in a Draft status and ignore any Unlinked Action notifications at this time. Ensure you have the Project ID and not the Project Name - this is available on the Project Home tab.

**Fields:**
- OAuth Client ID: https://oauth-redirect.googleusercontent.com/r/project-id
- Client secret: type_anything_you_WaNt2
- Authorization URL: https://ha.dumbtheranos.com/auth/authorize
- Token URL: https://ha.dumbtheranos.com/auth/token
- Cloud fulfillment URL: https://ha.dumbtheranos.com/api/google_assistant

<img src='./software/ha_integration.png' alt='Home Assistant Integration' width='600'>

## Create a Google Cloud Service Account

Click the Analytics tab to go to the [Google Cloud Console](https://console.cloud.google.com/apis/dashboard) and find the APIs & Services section. From here, create a new Service Account Credential:

<img src='./software/service_account.png' alt='Google Service Account' width='600'>

After the service account is created, download the JSON credentials file from Keys -> Add Key -> Create new key -> JSON:

<img src='./software/json_key.png' alt='Credentials' width='600'>

## Configure Google HomeGraph

Once credentials are saved, enable the [HomeGraph API](https://console.cloud.google.com/apis/library/homegraph.googleapis.com) in the Google Cloud console's Enabled APIs & services section. 

<img src='./software/HomeGraph.png' alt='HomeGraph API' width='600'>

## Configure Home Assistant

Inside Home Assistant, install the File Editor application then open the Web UI: 

<img src='./software/file_editor.png' alt='File Editor' width='600'>

In File Editor open the file named "configuration.yaml" and add the following lines of text:

``` yaml
google_assistant:
  project_id: chestnut-st
  service_account: !include SERVICE_ACCOUNT.json
  report_state: true
  exposed_domains:
    - script
```

<img src='./software/config.png' alt='configuration.yaml' width='600'>

Save the file and then upload the previously downloaded json credential file from the Google Console service account as SERVICE_ACCOUNT.json. The json file should be visible in the directory alongside configuration.yaml.

Restart Home Assistant / the Raspberry Pi.

This chunk of yml and the credentials will enable Google Home to run any script created within Home Assistant. As new projects are developed on Home Assistant OS they can reuse this configuration to accept voice commands through Google (without adding a subscription fee).

## Link Home Assistant to Google Home App

The final step is to add Home Assistant to the Google Home app. From your mobile device, open the Google Home app and click Add -> Link app or service -> Find integration under "Works with Google services". Select the Home Assistant integration associated with the project. Authorize and allow Google Home to import devices. 

<img src='./software/link_app.jpg' alt='Link to Google' width='200'>

You can test the voice commands on your Google Home now and they should function. Any new script added to Home Assistant will work with the voice commands on your Google Home. 
