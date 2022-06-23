# Generating the Readme.md file

The Readme.md file is generated using the jinja templating engine to include multiple md files and json properties into a standard template. 
* Different integration types, as defined in the integration-manifest.json, use different templates to assemble the final Readme.md file. 
* The integration-manifest.json will contain different properties depending on the integration type.

## Integration type templates
There are a number of integration types that may be defined in the integation-manifest.json property file.
* orchestrator 
* windows-orchestrator 
* orchestrator-registration 
* iot-orchestrator 
* registration-handler 
* ca-gateway 
* approval-handler 
* metadata 
* alert-handler 
* api-client 
* pam

At this time the pam and (universal) orchestrator integration types follow special rules to assemble the final Readme.md file. The process is backward-compatible and should not break _any_ integration not currently configured for the new template merging process

There are now 3 templates in use. One is a top-level template (readme.md.tpl). This template detects the integration_type defined in the integration-manifest.json file to include additional platform-specific templates
* pam: readme_platform_pam.md
* orchestrator: readme_platform_orchestrator.md (Universal only)

These templates are located in this actions repository in the readme-templates folder

## PAM Provider Integrations
The top-level readme.md.tpl will include the readme_platform_pam.md if the following conditions are true:
1. integration-manifest.json contains the definition integration-type = pam
1. integration-manifest.json contains the pamRegDLL property

If both properties are not present, the default behavior is to include only the readme_source.md file

The readme_platform_pam.md will include up to four (4) additional md files, one (1) of which is optional.  Additionally it is encouraged at this time to include 3 screenshots that appear in the Usage section of the readme.

Required files/sections in the readme-src folder:
* readme-paramtable.md: Table that appears in the Configuring Parameters section
* readme-config.md: Text that immediately follows the above section
* readme-register.md: XML string referenced in the Installation section

The three (3) screenshot images that appear in the usage section should be saved to the images folder as:
* settings.png
* config.png
* password.png

Any markdown in ./readme_source.md will be included after platform-specific markdown. This is still a required file. It is a good place to add any license information

An optional readme-src/readme-pre.md may be included for markdown that will appear at the top of the file. 


### Sample integration-manifest.json for PAM types
```yaml
{
  "$schema": "https://keyfactor.github.io/integration-manifest-schema.json",
  "integration_type": "pam",
  "name": "PAM Integration Template",
  "status": "prototype",
  "description": "This project is meant to be a template to quickly build a basic integration product build. Currently in dev, a work in progress,",
  "pamRegDLL":  "complete contents"
}
```

Notes: 
* integration_type must be set to pam
* pamRegDLL must be defined as a string and can be any value. Normally this is the name of a dll or "complete contents"

## Universal Orchestrator Integrations
The top-level readme.md.tpl will include the readme_platform_orchestrator.md as long as the integration-manifest.json contains:
1. integration-type = orchestrator
1. about property

If both properties are not present, the default behavior is to include only the readme_source.md file

The readme_platform_orchestrator.md includes a table of capabilities for the integration. Checkboxes will be displayed in the table when the associated boolean values are defined in the integration-manifest.json file.

Additional sections of the readme will be abstracted for templating. Watch this wiki page for updated procedures.

### Sample integration-manifest.json for Orchestrator types

```yaml
{
  "$schema": "https://keyfactor.github.io/integration-manifest-schema.json",
  "integration_type": "orchestrator",
  "name": "Integration Template",
  "status": "prototype",
  "description": "This project is meant to be a template to quickly build a basic integration product build. Currently in dev, a work in progress,",
  "about": {
    "orchestrator": {
      "win": {
        "supportsCreateStore": true,
        "supportsDiscovery": true,
        "supportsManagementAdd": false,
        "supportsManagementRemove": false,
        "supportsReenrollment": true,
        "supportsInventory": true,
        "platformSupport": "Unused"
      },
      "linux": {
        "supportsCreateStore": true,
        "supportsDiscovery": false,
        "supportsManagementAdd": false,
        "supportsManagementRemove": false,
        "supportsReenrollment": true,
        "supportsInventory": true,
        "platformSupport": "Unused"
      }
    }
  }
```

Notes: 
* integration_type must be set to orchestrator
* about must exist - this helps to prevent failed builds for older projects
