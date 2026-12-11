# Smals Web Components

This repository contains web components and libraries published by **Smals VZW**
(CBE nr. 0308.357.555, head office at Fonsnylaan 20, 1060 Brussels, Belgium).

These components are made available in collaboration with sponsoring members of Smals,
for the benefit of recognized and authorized **health care provider IT solutions editors** (the _Integrators_).

## Purpose

The goal of this repository is to enable authorized Integrators to:

- Use, adapt and integrate the components into their own healthcare IT solutions.
- Contribute improvements in a collaborative, generic, and reusable manner.
- Ensure quality, backward compatibility, and avoid regressions in shared code.

## 📘 Context

The medical industry is characterized by continuous innovation and rapid transformation, driven by technological
progress and evolving healthcare standards.

To keep pace with these changes, stakeholders such as hospitals, clinics, and laboratories must constantly adopt new
technologies and update their practices accordingly.

As a result, medical software must meet several critical requirements:

- **Regulatory Compliance**: Ensure consistent alignment with current healthcare regulations and standards.

- **Data Security**: Implement strong security measures to safeguard sensitive patient information.

- **Seamless Integration**: Offer flexible and interoperable interfaces to ensure compatibility with other healthcare
  systems and support efficient data exchange.

- **Accessibility and Usability**: Provide an intuitive, user-friendly interface tailored to the needs of healthcare
  professionals.

To address these legal and technical challenges, web component technology has been selected. This approach enables the
development and delivery of a centralized, reusable set of features that can be easily shared and integrated by various
healthcare partners.

⚠️ Please note: The Web Components are still under active development and may undergo changes. We will provide advance
notifications to help you prepare for any upcoming updates. This documentation will be updated accordingly to reflect
those changes. ⚠️

## ✅ Prerequisite

Before you start using the Web Components, you must first complete the onboarding process with eHealth. The Web
Components require a valid access token issued specifically for your personal **public Client ID**.

In a **P2M** context, token exchange is required and must be configured during onboarding.
In an **M2M** context, token exchange is not supported; required IAM tokens must be obtained directly
(see [M2M integration](#m2m-machine-to-machine-integration)).

## 🧩 Available Web Component

Three Web Components are available :

1. **Create prescription** : this Web Component allows the creation of referral prescription as a healthcare
   professional and for a specific patient.
2. **Details of a prescription** : this Web Component is presenting the details of a referral prescription for a
   specific patient.
3. **List of prescriptions** : this Web Component is presenting the available prescriptions for a specific patient in a
   paginated list.

The webcomponents are available through npm install. The acceptance URLs below are only provided to
view a running example and must not be used to load the components in your application (see the
decommission notice below the table).

|      Component       | Component name                      | npm package                                                                    |                                                                 Acceptance URL                                                                 |
| :------------------: | ----------------------------------- | ------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------: |
| Create prescription  | nihdi-referral-prescription-create  | https://www.npmjs.com/package/@smals-belgium-shared/uhmep-prescription-create  |  [wc-create-prescription](https://wwwacc.referral-prescription.ehealth.fgov.be/web-components/prescription-create/wc-prescription-create.js)   |
| Prescription details | nihdi-referral-prescription-details | https://www.npmjs.com/package/@smals-belgium-shared/uhmep-prescription-details | [wc-prescription-details](https://wwwacc.referral-prescription.ehealth.fgov.be/web-components/prescription-details/wc-prescription-details.js) |
|  List prescriptions  | nihdi-referral-prescription-list    | https://www.npmjs.com/package/@smals-belgium-shared/uhmep-prescription-list    |     [wc-list-prescriptions](https://wwwacc.referral-prescription.ehealth.fgov.be/web-components/prescription-list/wc-prescription-list.js)     |

> ⚠️ **Decommission notice — direct loading from the acceptance URL**
>
> Referencing the Web Components directly from the acceptance URL
> (`https://wwwacc.referral-prescription.ehealth.fgov.be/web-components/...`) is **no longer supported**.
> This consumption mode has been **decommissioned since version 3.0.0** and will disappear in version 4.
>
> The only supported integration is via the **npm packages**: install the package,
> bundle it with your application and serve the resulting files from your own infrastructure.

### 🔌 Wrapper Integration

If you are building a patient-facing interface using the [shared-myhealth-wc-integration package](https://www.npmjs.com/package/@smals-belgium/myhealth-wc-integration) together with the [design kit](https://www.npmjs.com/package/@myhealth-belgium/design-kit),
we provide ready-made wrappers to get you started. See the [wrapper integration guide](docs/README-WRAPPERS.md).

### Input/output contract

Web Components are designed to take input values and provide output events as feedback to the parent container.

#### Inputs

Here are the detailed input data structures expected by the Web Components :

| Create prescription                                | Allowed values                                   | Mandatory | Default | Description                                                                                        |
| -------------------------------------------------- | ------------------------------------------------ | :-------: | ------- | -------------------------------------------------------------------------------------------------- |
| **lang**: string                                   | 'fr-BE' / 'nl-BE' / 'de-BE' / 'en-GB'            |    ❎     | 'fr-BE' | The lang parameter can be used to control the rendering language of the component.                 |
| **patientSsin**: string                            | Any valid SSIN                                   |    ❎     | N/A     | The SSIN of the patient for which the prescription should be created.                              |
| **initialValues**: CreatePrescriptionInitialValues | See the [data structure table](#data-structures) |    ❎     | N/A     | Give the initial context to the component. More details are given below the related data structure |
| **services**: ComponentServices                    | See the [data structure table](#data-structures) |    ✅     | N/A     | Provide the methods to retrieve the access and id tokens. `getIdToken` is required.                |

| List prescriptions              | Allowed values                                   | Mandatory | Default | Description                                                                        |
| ------------------------------- | ------------------------------------------------ | :-------: | ------- | ---------------------------------------------------------------------------------- |
| **lang**: string                | 'fr-BE' / 'nl-BE' / 'de-BE' / 'en-GB'            |    ❎     | 'fr-BE' | The lang parameter can be used to control the rendering language of the component. |
| **patientSsin**: string         | Any valid SSIN                                   |    ❎     | N/A     | The SSIN of the patient for which the prescription should be listed.               |
| **requesterSsin**: string       | Any valid SSIN                                   |    ❎     | N/A     | The requestor SSIN for which the prescriptions/proposals should be loaded.         |
| **performerSsin**: string       | Any valid SSIN                                   |    ❎     | N/A     | The performer SSIN for which the prescriptions/proposals should be loaded.         |
| **services**: ComponentServices | See the [data structure table](#data-structures) |    ✅     | N/A     | Provide the method to retrieve the access token.                                   |
| **intent**: string              | order / proposal                                 |    ✅     | N/A     | Indicates if the list should display the proposals or the prescriptions.           |

| Prescription details            | Allowed values                                   | Mandatory | Default | Description                                                                         |
| ------------------------------- | ------------------------------------------------ | :-------: | ------- | ----------------------------------------------------------------------------------- |
| **lang**: string                | 'fr-BE' / 'nl-BE' / 'de-BE' / 'en-GB'            |    ❎     | 'fr-BE' | The lang parameter can be used to control the rendering language of the component.  |
| **patientSsin**: string         | Any valid SSIN                                   |    ❎     | N/A     | The SSIN of the patient for which the prescription should be listed.                |
| **prescriptionId**: string      | Any valid prescription/proposal identifier       |    ✅     | N/A     | The prescription/proposal identifier for which the details should be displayed.     |
| **services**: ComponentServices | See the [data structure table](#data-structures) |    ✅     | N/A     | Provide the methods to retrieve the access and id tokens. `getIdToken` is required. |
| **intent**: string              | order / proposal                                 |    ✅     | N/A     | Indicates the nature of the loaded resource, either a proposals or a prescriptions. |

ℹ️ When a translation file is not available for the requested `lang`, the component displays an informative
message and keeps the content available in the other languages.

#### Data structures

```typescript
/**
 * intent (required) : the value can be either order | proposal, 'order' should be specified when creating a prescription,
 *                     while 'proposal' should be specified when creating a proposal.
 * initialPrescriptionType (optional) : the value can be one of the ones listed in the list right bellow the code snippet or left empty.
 *                                      If the value is not provided, the web component will first open a modal panel that lets the user
 *                                      choose the prescription type from a list.
 * initialPrescription (optional) : the prescription to be extended, only required when the extend parameter is set to true.
 * initialModelId (optional) : the id of the model to be used in order to create a prescription.
 * extend (optional) : true if the prescription should be extended, false otherwise.
 * */
interface CreatePrescriptionInitialValues {
  intent: string;
  initialPrescriptionType?: string;
  initialPrescription?: ReadRequestResource;
  initialModelId?: number;
  extend?: boolean;
}

/**
 * The services allowing the retrieval of the access and id tokens.
 * getAccessToken (required) : the method expects to retrieve the access token related to specified audience.
 * getIdToken (optional) : the method expects to retrieve the id token related to the current user. Only required
 *                         when using the details web component.
 *                         ⚠️ See "Organization-specific requirements" below for stricter rules.
 */
interface ComponentServices {
  getAccessToken: (audience?: string) => Promise<string | null>;
  getIdToken?: () => IdToken;
}

type Professional = {
  [key in keyof LowercaseDiscipline]?: {
    recognised: boolean;
    nihii11: string;
  };
};

interface Personal {
  lastName: string;
  firstName: string;
  ssin: string;
}

type UserProfile = Personal & Professional;

interface IdToken {
  userProfile: UserProfile;
}
```

To create a prescription, you can choose to explicitly provide the _initialPrescriptionType_ parameters in the _CreatePrescriptionInitialValues_.
One of the following values can be provided with the intent value _**order**_ :

- ASSISTING_WITH_PERSONAL_HYGIENE
- BLEEDING
- CHRONIC_PERITONEAL_DIALYSIS
- DIABETIC_EDUCATION_FOR_PATIENTS_WITH_CARE_PATH
- DIABETIC_EDUCATION_FOR_PATIENTS_WITH_MODEL_OF_CARE
- DIABETIC_EDUCATION_FOR_PATIENTS_WITHOUT_CARE_PATH
- DIABETIC_EDUCATION_VIA_CONVENTION_CENTER
- GLYCEMIC_TEST
- MEDICATION_PREPARATION_PSYCHIATRIC_PATIENT
- PARAMETERS
- SAMPLING
- GENERIC

The following value can be provided along with the _**proposal**_ intent :

- ANNEX_81

##### Organization-specific requirements

When logged in as an **organization**, `getIdToken` is **required** for
all components (`create`, `list`, and `details`) and must return an
`IdToken` matching the following structure:

```typescript
type LowercaseOIDCKeys = keyof LowercaseEnumKeys<typeof OIDC>;

/**
 * NIHII identifier in the **11-digit** format (NIHII-11).
 * The 8-digit format (NIHII-8) is not accepted.
 *
 * @example "12345678901"
 */
type Organization = {
  [K in LowercaseOIDCKeys]?: {
    nihii: string;
    name?: string;
  };
};

interface Organizations {
  organizations?: Organization[];
}

export type UserProfile = Personal & Professional & Organizations;

interface IdToken {
  userProfile: UserProfile;
}
```

Example:

```json
interface IdToken {
  userProfile: {
    ssin: '00000000097',
    firstName: 'John',
    lastName: 'Doe',
    gender: 'M',
    physician: {
      recognised: true,
      nihii11: '00000080001'
    },
    organizations: [
      {
        hospital: {
          nihii: '12345678901',
          name: 'Hospital Name'
        }
      }
    ]
  }
}
```

> **Note:** Omitting `getIdToken` for organizations, or returning a
> token that doesn't match this shape, will cause the component to fail.

> **Note:** Since version 2.1.0, the `userProfile` may contain **both** an `organizations` entry and a
> professional discipline key. In that case the components act **on behalf of that professional within
> the connected organization** (see [M2M integration](#m2m-machine-to-machine-integration)).

### M2M (Machine-to-Machine) integration

The Web Components can be integrated in a **Machine-to-Machine (M2M)** context, where an
**organization** (e.g. a hospital) drives the flow through a system account rather than an
individual healthcare professional. In this mode the components act
**on behalf of the connected organization**, identified by its NIHDI/NIHII number.

M2M is not a separate build or a dedicated input flag: the components automatically switch to the
**organization** behaviour based on the token you provide. The determining factor is that the
`userProfile` returned by `getIdToken` contains an `organizations` array.

#### Prerequisites

Note : all information regarding the required scopes and their configuration as part of the eHealth onboarding process is documented in the [UHMEP eReferral Integration Guide](https://www.ehealth.fgov.be/ehealthplatform/fr/service-ereferral)

In an M2M context, IAM token exchange is not supported. Token exchange is only applicable in a P2M authentication context.
The integrating application must therefore obtain the required access tokens directly from IAM:

For **pseudonymisation-related operations**, request a token with the following scopes:

- pseudo:api:pseudonymize
- pseudo:api:identify
- nihdi:uhmep:pseudo
- openid
- iam:authz

For **organization-related operations**, request a token with the following scopes:

- nihdi:uhmep:organization
- openid
- iam:authz

The Web Components request the appropriate token through the getAccessToken(audience) callback:

- when `audience` is empty, `getAccessToken(audience)` must return the access token with the `pseudonymization` scopes;
- when `audience` is provided, `getAccessToken(audience)` must return the access token with the `organisation` scopes.

The integrating application is responsible for requesting and orchestrating these tokens.

#### Providing the organization identity

In M2M mode, `getIdToken` is **required** and its `userProfile` **must** expose the connected
organization through the `organizations` array. The organization NIHII **must** be provided in the
**11-digit format (NIHII-11)**; the 8-digit format (NIHII-8) is not accepted. Only a single
organization entry is supported.

The key of the organization entry is the organization type.

```typescript
interface ComponentServices {
  // Returns the (exchanged) access token for the requested audience.
  getAccessToken: (audience?: string) => Promise<string | null>;
  // In M2M mode, MUST return the organization identity (NIHII-11).
  getIdToken?: () => IdToken;
}
```

Example of an organization `IdToken` suitable for M2M (organization acting as itself):

```json
{
  "userProfile": {
    "organizations": [
      {
        "hospital": {
          "nihii": "12345678901",
          "name": "Hospital Name"
        }
      }
    ]
  }
}
```

> ⚠️ An organization-only `IdToken` **must not** contain personal data (`ssin`, `firstName`, `lastName`,
> `gender`). If an `ssin` is present, the components consider that the organization acts on behalf of
> that person, without a professional discipline: the organization then gets no permissions and no
> actions are available in the components (e.g. the action menu of the prescription details is not shown).
> To act on behalf of a professional, add the professional discipline key (see below).

> ℹ️ Since version 2.1.0, two organization modes are supported, both detected from the ID token:
>
> - **Organization only** (`organizations`, no professional discipline key): the components act as the
>   organization itself. The organization NIHII-11 is used as requester / assignee.
> - **Organization acting for a professional** (`organizations` **and** a professional discipline key such
>   as `physician` or `nurse`): the components act on behalf of that professional **within** the connected
>   organization. The professional SSIN is used to resolve the tasks of that professional, while the
>   organization NIHII-11 is used to qualify the assignments as internal (see below).

Example of an `IdToken` for an organization acting on behalf of one of its professionals:

```json
{
  "userProfile": {
    "ssin": "00000000097",
    "firstName": "John",
    "lastName": "Doe",
    "gender": "M",
    "nurse": {
      "recognised": true,
      "nihii11": "00000080001"
    },
    "organizations": [
      {
        "hospital": {
          "nihii": "12345678901",
          "name": "Hospital Name"
        }
      }
    ]
  }
}
```

#### Internal and external assignments

Assignments performed while an organization is connected are qualified automatically:

- **Internal**: the caregiver belongs to the connected organization. This is the case for the
  auto-assignment flow, for the self-assignment of a professional acting within its organization and
  for the start of an execution period in that context. The organization NIHII-11 taken from the ID
  token is transmitted along with the request.
- **External**: any other assignment, typically the assignment or transfer to a caregiver searched
  outside of the organization.

No additional input or output is required from the host application: the qualification is entirely
derived from the ID token described above.

#### Component behaviour in M2M

- **Create** and **Details**: the connected organization (NIHII-11) is used as the requester /
  assignee where applicable.
- **List**: use the `requesterSsin` and/or `performerSsin` inputs to scope the prescriptions or
  proposals to the relevant party, together with the `intent` input (`order` / `proposal`).

#### Auto-assignment of caregivers

In an M2M context, the **Prescription details** component does not embed its own professional search
UI for auto-assignment. Instead it delegates the retrieval of caregivers to the host application
through the [`wcDetailsEvent`](#the-wcdetailsevent-output) output. When the auto-assignment flow is
started, the component emits a `FETCH_PROFESSIONAL_DATA` event; the host **must** `resolve` the
payload with the list of caregivers to assign (`AssignCareGiverResource[]`), or `reject` it if the
data cannot be provided. See [The `wcDetailsEvent` output](#the-wcdetailsevent-output) for the full
data structures and an example.

### Outputs

Here are the output data structures emitted by the Web Components :

| Create prescription                | List prescriptions                                          | Prescription details                           |
| ---------------------------------- | ----------------------------------------------------------- | ---------------------------------------------- |
| **prescriptionsCreated**: string[] | **clickOpenDetail** : ReadRequestResource OR ModelEntityDto | **clickDuplicate**: ReadRequestResource        |
| **clickCancel**: void              | **clickCreateDetail** : SelectedTemplate                    | **clickExtend**: ReadRequestResource           |
| **modelCreated**: void             |                                                             | **clickPrint**: Blob                           |
|                                    |                                                             | **clickDownload**: Blob                        |
|                                    |                                                             | **clickOpenExtendedDetail**: string            |
|                                    |                                                             | **proposalApproved**: {prescriptionId: string} |
|                                    |                                                             | **proposalRejected**: boolean                  |
|                                    |                                                             | **wcDetailsEvent**: WcDetailsEvent             |

ℹ️ Upon successful prescription creation, the Web Component triggers the prescriptionsCreated event and provides the list of identifiers for the prescriptions that were just created.
A list of one element will be returned in case of a single prescription creation.

#### The `wcDetailsEvent` output

The **Prescription details** Web Component emits a `wcDetailsEvent` custom event whenever it needs the
host application to provide data that only the host can supply. This is a **request/response** event: the
Web Component asks a question, and the host **must** answer by calling either `resolve` or `reject` on the
callbacks contained in the event payload.

⚠️ The event payload is delivered inside the standard `event.detail` property of the custom event. The host
**must** call exactly one of `resolve` or `reject`. If neither is called, the Web Component stays in a
loading state and the corresponding action never completes.

Currently a single event type is emitted:

- **`FETCH_PROFESSIONAL_DATA`**: triggered when the user starts the auto-assignment flow and the Web
  Component needs the list of professionals (caregivers) to assign. The host is expected to present its own
  selection UI and then `resolve` the payload with the selected caregivers, or `reject` it if the user
  cancels or the data cannot be retrieved. This event type is only valid in the context of **M2M**

##### Data structures

```typescript
/**
 * The standard payload emitted by the Web Component.
 * This structure is found inside the `event.detail` property of the custom event.
 */
type WcDetailsEvent = FetchDataEvent;

interface FetchDataEvent {
  /** Triggered when the Web Component requires a list of professionals. */
  type: 'FETCH_PROFESSIONAL_DATA';
  /**
   * Contains the promise callbacks. The host MUST call either resolve or reject,
   * otherwise the internal request will keep waiting.
   */
  payload: {
    /** Call this with an array of AssignCareGiverResource objects to fulfill the request. */
    resolve: (data: AssignCareGiverResource[]) => void;
    /**
     * Call this with a reason if the data cannot be fetched.
     * This will cancel the loading state.
     */
    reject: (reason?: unknown) => void;
  };
}

/**
 * A caregiver to be assigned to the prescription.
 * ssin (required) : the SSIN of the caregiver to assign.
 * role (required) : the role/discipline of the caregiver.
 * executionStartDate (optional) : the start date of the execution, in ISO date format (YYYY-MM-DD).
 */
interface AssignCareGiverResource {
  ssin: string;
  role: string;
  executionStartDate?: string;
}
```

##### Example

```html
<html>
  <head>
    ...
  </head>
  <body>
    <script>
      ...
      // Creation of the custom element
      const details = document.createElement('nihdi-referral-prescription-details');
      ...
      // Listener answering the Web Component's data request
      details.addEventListener('wcDetailsEvent', event => {
        // The payload is delivered inside event.detail
        const { type, payload } = event.detail;

        if (type === 'FETCH_PROFESSIONAL_DATA') {
          try {
            // Provide the caregivers selected by the host application
            const caregivers = [
              { ssin: '00000000000', role: 'nurse', executionStartDate: '2026-01-01' },
            ];
            // The host MUST resolve...
            payload.resolve(caregivers);
          } catch (error) {
            // ...or reject, otherwise the component stays in a loading state
            payload.reject('User cancelled caregiver assignment');
          }
        }
      });
    </script>
  </body>
</html>
```

#### Data structures

```typescript
interface ReadRequestResource {
  id?: string;
  shortCode?: string;
  patientIdentifier?: string;
  referralTask?: ReferralTaskResource;
  performerTasks?: Array<PerformerTaskResource>;
  organizationTasks?: Array<OrganizationTaskResource>;
  templateCode?: string;
  authoredOn?: string;
  requester?: HealthcareProResource;
  status?: RequestStatus;
  category?: string;
  period?: PeriodResource;
  responses?: { [key: string]: any };
  intent?: string;
  pseudonymizedKey?: string;
  kid?: string;
  note?: string;
  extendedShortId?: string;
}

interface ModelEntityDto {
  id?: number;
  creationDate?: string;
  label?: string;
  nihii11?: string;
  modelData?: { [key: string]: any };
  templateVersionId?: number;
  templateId?: number;
  templateCode?: string;
}
```

## Showcase

Sample code examples are provided to help you get started with integrating the Web Components. These examples
demonstrate how to set up the components using a basic (vanilla) stack of HTML, CSS, and JavaScript, serving as a
foundation you can adapt to your own project or framework.

You can check how each web component is setup by going to :

- the create-prescription showcase [here](showcase/create/index.html)
- the list-prescriptions showcase [here](showcase/list/index.html)
- the prescription-details showcase [here](showcase/details/index.html)

### Authentication

Use your preferred authentication library to perform the authentication process via I.AM Connect from eHealth. In the
showcase, we have made the choice to use the [Keycloak javascript library](https://www.npmjs.com/package/keycloak-js) (
version 26+ is mandatory for compatibility reason with I.AM Connect).

In the showcase, the library is initialized via the following instruction

```html
<!-- Referencing the script -->
<html>
  <head>
    <script src="../lib/keycloak.js"></script>
  </head>
  <body>
    <script>
      // Setting the environment dynamically
      const keycloak = getKeycloakConfigurationForEnv();
      // Initialization of the authentication library
      keycloak.init({ onLoad: 'login-required', checkLoginIframe: false }).then(function (authenticated) {
        // User is successfully authenticated
      });

      /**
       * Returns a new Keycloak configuration object for the current environment.
       *
       * This function creates and returns an instance of the Keycloak client
       * configured with the predefined parameters such as the Keycloak server URL,
       * realm, and client ID. This setup is typically used to initialize the Keycloak
       * JavaScript adapter in frontend applications.
       *
       * @function
       * @returns {Keycloak} A Keycloak instance configured with:
       *  - `url`: "https://authentication/server/auth/endpoint"
       *  - `realm`: "myRealm"
       *  - `clientId`: "myClientId"
       *
       */
      function getKeycloakConfigurationForEnv() {
        return new Keycloak({
          url: `https://api-acpt.ehealth.fgov.be/auth`,
          realm: `healthcare`,
          clientId: `nihdi-uhmep-hcp`,
        });
      }
    </script>
  </body>
</html>
```

### Reference the Web Component resources

To continue configuring the Web Components, it is necessary to add the references to the Web Component specific
resources. Web Components resources are composed of a Javascript file (for clarity, only the additional resources
are shown in the following sample code) :

```html
<html>
  <head>
    <script src="../lib/keycloak.js"></script>
  </head>
  <body>
    ...

    <!-- Web component script at the end -->
    <script
      src="@smals-belgium-shared/uhmep-prescription-create/build/uhmep-prescription-create.js"
      type="module"></script>
  </body>
</html>
```

ℹ️ The script **must** be served by your own application, from the bundle installed through the npm
package. Pointing the `src` attribute to the acceptance URL is deprecated and will no longer be
possible as from version 3.0.0 (see the [deprecation notice](#-available-web-component)) and will
disappear in version 4.

### Web Component creation

```html
<html>
  <head>
    ...
  </head>
  <body>
    <script>
      ...
      keycloak.init({ onLoad: 'login-required', checkLoginIframe: false })
        .then(function(authenticated) {
          // Creation of the custom element
          const create = document.createElement('nihdi-referral-prescription-create');
        ...
        })
    </script>
  </body>
</html>
```

### Inputs and outputs

```html
<html>
  <head>
    ...
  </head>
  <body>
    <script>
      ...
      keycloak.init({ onLoad: 'login-required', checkLoginIframe: false })
        .then(function(authenticated) {
          // Creation of the custom element
          const create = document.createElement('nihdi-referral-prescription-create');
        ...
          // Input injecting the initial values
          create.initialValues = {
            'intent': 'order',
            'initialPrescriptionType': 'ASSISTING_WITH_PERSONAL_HYGIENE'
          };
          // Input for the language
          create.lang = navigator.language.includes('nl') || navigator.language.includes('fr') ? navigator.language : 'fr-BE';
          // Callback method to get a token from the authentication library
          const exchangedToken = async (audience) => await exchangeToken(keycloak.token, keycloak.clientId, audience)
          create.services = {
            'getAccessToken': (audience) => {
              if (audience) {
                return Promise.resolve(exchangedToken(audience))
              } else {
                return Promise.resolve(keycloak.token);
              }
            },
            // Required: the id token describing the connected user (professional and/or organization)
            'getIdToken': () => keycloak.idTokenParsed
          };
          // Listener function to get feedback from the Web Component after the prescription has been successfully created
          create.addEventListener('prescriptionsCreated', () => {
            // Simply logging but more advanced logic can be added
            console.log('Prescriptions successfully created');
          });
        })
    </script>
  </body>
</html>
```

## Compatibility

The Web Components are built Angular, so their browser compatibility follows the [Angular's official support](https://angular.dev/reference/versions#browser-support), which is the two most recent browser versions. The Web components currently use **Angular 22**.

## Styles and override

The styles are embedded within the web component, so do not load the component in an iframe.
This will break the styling.

As previously mentioned, the web components were developed using the Angular framework in combination with the Angular Material library.
Therefore, the styles can be customized by overriding Angular Material variables.

Below is a complete list of the variables that can be overridden:

### Default variables

- --mh-default-font-family;

# Nihdi Referral Prescription - CSS Custom Properties

---

## Nihdi Referral Prescription List

### Body Medium

- --mat-sys-body-medium
- --mat-sys-body-medium-font
- --mat-sys-body-medium-line-height
- --mat-sys-body-medium-size
- --mat-sys-body-medium-tracking
- --mat-sys-body-medium-weight

### Label Large

- --mat-sys-label-large
- --mat-sys-label-large-font
- --mat-sys-label-large-line-height
- --mat-sys-label-large-size
- --mat-sys-label-large-tracking
- --mat-sys-label-large-weight
- --mat-sys-label-large-weight-prominent

### Title Small

- --mat-sys-title-small-tracking

### Heading Small

- --mat-sys-headline-small
- --mat-sys-headline-small-font
- --mat-sys-headline-small-line-heigh
- --mat-sys-headline-small-size
- --mat-sys-headline-small-tracking
- --mat-sys-headline-small-weight

### Paginator / Corners

- --mdc-outlined-text-field-container-shape
- --mat-sys-corner-extra-small
- --mat-select-enabled-arrow-color
- --mat-sys-dragged-state-layer-opacity
- --mat-sys-focus-state-layer-opacity
- --mat-sys-hover-state-layer-opacity
- --mat-sys-pressed-state-layer-opacity

### Surface Colors

- --mat-sys-on-surface-variant
- --mat-sys-surface-container
- --mat-select-focused-arrow-color
- --mat-sys-on-secondary-container

### Toggle / Switch

- --mat-sys-corner-full
- --mat-slide-toggle-label-text-color
- --mat-slide-toggle-label-text-size
- --mat-slide-toggle-unselected-icon-color
- --mat-slide-toggle-track-outline-color
- --mat-slide-toggle-unselected-track-color
- --mat-slide-toggle-unselected-handle-color
- --mat-slide-toggle-unselected-hover-handle-color
- --mat-slide-toggle-unselected-hover-track-color
- --mat-slide-toggle-unselected-focus-handle-color
- --mat-slide-toggle-unselected-focus-track-color
- --mat-slide-toggle-unselected-pressed-handle-color
- --mat-slide-toggle-unselected-pressed-track-color
- --mat-slide-toggle-selected-icon-color
- --mat-slide-toggle-selected-track-color
- --mat-slide-toggle-selected-handle-color
- --mat-slide-toggle-selected-hover-handle-color
- --mat-slide-toggle-selected-hover-track-color
- --mat-slide-toggle-selected-focus-handle-color
- --mat-slide-toggle-selected-focus-track-color
- --mat-slide-toggle-selected-pressed-handle-color
- --mat-slide-toggle-selected-pressed-track-color

### Tooltip

- --mat-sys-body-small-font
- --mat-sys-body-small-size
- --mat-sys-body-small-weight
- --mat-sys-body-small-line-height
- --mat-sys-body-small-tracking
- --mat-sys-inverse-surface
- --mat-sys-inverse-on-surface

### Card

- --mdc-elevated-card-container-color
- --mat-sys-corner-medium
- --mdc-elevated-card-container-elevation
- --mat-sys-level1
- --mh-card-link-text

### Buttons

- --mat-sys-primary
- --mat-sys-on-primary

### Dialog

- --mdc-dialog-subhead-color
- --mdc-dialog-subhead-size
- --mdc-dialog-subhead-weight

### Form Fields

- --mdc-outlined-text-field-error-outline-color
- --mdc-outlined-text-field-outline-width
- --mdc-outlined-text-field-error-focus-outline-color
- --mdc-outlined-text-field-error-hover-outline-color
- --mh-label-field-error-color

---

## Nihdi Referral Prescription Create

### Buttons

- --evf-button-toggle-animations-enabled-padding
- --evf-button-toggle-mat-pseudo-checkbox-width
- --evf-button-toggle-mat-pseudo-checkbox-height
- --evf-button-toggle-checked-padding-left
- --mh-mat-button-error-color
- --mh-mat-button-error-decoration
- --mat-sys-primary
- --mat-sys-on-primary
- --mat-standard-button-toggle-text-color
- --mat-standard-button-toggle-divider-color
- --mat-sys-corner-full
- --mat-text-button-horizontal-padding
- --mat-standard-button-toggle-selected-state-text-color
- --mat-standard-button-toggle-height

### Form Fields

- --mat-form-field-container-height
- --mat-form-field-filled-with-label-container-padding-top
- --mat-form-field-filled-with-label-container-padding-bottom
- --mat-form-field-error-background-color
- --mat-form-field-error-text-color
- --mdc-outlined-text-field-error-outline-color
- --mdc-outlined-text-field-outline-width
- --mdc-outlined-text-field-error-focus-outline-color
- --mdc-outlined-text-field-error-hover-outline-color
- --mdc-outlined-text-field-container-shape
- --mdc-outlined-text-field-outline-color
- --mdc-outlined-text-field-input-text-color
- --evf-input-number-field-max-width
- --evf-input-text-field-max-width
- --evf-input-date-field-max-width
- --evf-select-field-max-width
- --mh-label-invalid-color
- --mat-form-field-container-vertical-padding
- --mat-form-field-container-height
- --mat-sys-surface-container
- --evf-textarea-margin-left

### Info Block

- --evf-infoblock-radius-small
- --evf-infoblock-background-color
- --evf-infoblock-heading-color
- --evf-infoblock-body-color
- --evf-infoblock-matrial-icon-color
- --evf-infoblock-max-width

### Typography / Labels

- --mdc-typography-body2-font-size
- --mdc-typography-body2-line-height
- --mat-sys-body-large-line-height
- --mat-sys-body-large-size
- --mat-sys-body-small-size
- --evf-typography-body-color
- --evf-typography-label-margin
- --evf-typography-body2-color
- --evf-typography-label-empty-height
- --mat-sys-body-large
- --mat-sys-body-large-font
- --mat-sys-body-large-tracking
- --mat-sys-body-large-weight
- --mat-sys-label-large
- --mat-sys-label-large-font
- --mat-sys-label-large-line-height
- --mat-sys-label-large-size
- --mat-sys-label-large-tracking
- --mat-sys-label-large-weight
- --mat-sys-label-large-weight-prominent
- --mat-sys-body-medium-font
- --mat-sys-body-medium-size

### Dialog

- --mdc-dialog-subhead-color
- --mdc-dialog-subhead-size
- --mdc-dialog-subhead-weight

### Datepicker

- --mat-datepicker-calendar-date-hover-state-background-color
- --mat-sys-on-surface
- --mat-sys-hover-state-layer-opacity
- --mat-datepicker-calendar-container-shape
- --mat-sys-surface-container-high
- --mat-sys-on-surface-variant
- --mdc-text-button-label-text-color
- --mat-datepicker-calendar-container-elevation-shadow
- --mat-datepicker-calendar-period-button-icon-color
- --mat-sys-pressed-state-layer-opacity
- --mat-icon-button-focus-state-layer-opacity

### Layout / Row Spacing

- --evf-row-column-gap
- --evf-row-column-gap-l

### Expansion Panel

- --mat-expansion-header-expanded-state-height
- --mh-accordion-box-shadow
- --mh-accordion-border-bottom
- --mat-expansion-container-shape
- --mh-mat-expansion-container-not-expanded-shape
- --mh-mat-expansion-gap
- --mh-expansion-panel-textarea-max-width

### Expansion Panel Text Area

- --mh-expansion-text-area-border-bottom

### Dialog

- --mdc-dialog-subhead-color
- --mdc-dialog-subhead-size
- --mdc-dialog-subhead-weight

### Heading Small

- --mat-sys-headline-small
- --mat-sys-headline-small-font
- --mat-sys-headline-small-line-heigh
- --mat-sys-headline-small-size
- --mat-sys-headline-small-tracking
- --mat-sys-headline-small-weight

### Multiselect

- --mh-multiselect-overlay-min-height

### Container

- --mh-prescription-create-container-max-width-s
- --mh-prescription-create-container-max-width-m
- --mh-prescription-create-container-max-width-l

---

## Nihdi Referral Prescription Details

### Box Shadows

- --mat-sys-level0
- --mat-sys-level1
- --mat-sys-level2
- --mat-sys-level3
- --mat-sys-level4
- --mat-sys-level5

### Body Large

- --mat-sys-body-large
- --mat-sys-body-large-font
- --mat-sys-body-large-line-height
- --mat-sys-body-large-size
- --mat-sys-body-large-tracking
- --mat-sys-body-large-weight

### Body Medium

- --mat-sys-body-medium
- --mat-sys-body-medium-font
- --mat-sys-body-medium-line-height
- --mat-sys-body-medium-size
- --mat-sys-body-medium-tracking
- --mat-sys-body-medium-weight

### Label Large

- --mat-sys-label-large
- --mat-sys-label-large-font
- --mat-sys-label-large-line-height
- --mat-sys-label-large-size
- --mat-sys-label-large-tracking
- --mat-sys-label-large-weight
- --mat-sys-label-large-weight-prominent

### Heading Small

- --mat-sys-headline-small
- --mat-sys-headline-small-font
- --mat-sys-headline-small-line-height
- --mat-sys-headline-small-size
- --mat-sys-headline-small-tracking
- --mat-sys-headline-small-weight

### Buttons

- --mat-sys-primary
- --mat-sys-on-primary
- --mdc-outlined-button-container-shape
- --mat-sys-dragged-state-layer-opacity
- --mat-sys-focus-state-layer-opacity
- --mat-sys-hover-state-layer-opacity
- --mat-sys-pressed-state-layer-opacity
- --mdc-outlined-button-outline-width
- --mdc-outlined-button-label-text-weight
- --mdc-protected-button-container-shape
- --mdc-protected-button-label-text-weight
- --mdc-protected-button-container-color
- --mdc-filled-button-container-shape

### Link Button

- --mh-text-button-link-text-color
- --mh-text-button-link-text-padding
- --mh-text-button-link-height
- --mh-text-button-link-text-weight
- --mh-text-button-link-text-decoration
- --mh-text-button-link-text-hover-weight
- --mh-text-button-state-layer-color

### Dialog

- --mdc-dialog-subhead-color
- --mdc-dialog-subhead-size
- --mdc-dialog-subhead-weight

### Tooltip

- --mat-sys-corner-extra-small
- --mat-sys-body-small-font
- --mat-sys-body-small-size
- --mat-sys-body-small-weight
- --mat-sys-body-small-line-height
- --mat-sys-body-small-tracking
- --mat-sys-inverse-surface
- --mat-sys-inverse-on-surface

### Icons

- --mh-prescriber-details-icon-color

### Form Fields

- --mdc-outlined-text-field-error-outline-color
- --mdc-outlined-text-field-outline-width
- --mdc-outlined-text-field-error-focus-outline-color
- --mdc-outlined-text-field-container-shape
- --mat-form-field-error-text-color
- --mat-standard-button-toggle-selected-state-text-color
- --mat-sys-body-small-size
- --mat-standard-button-toggle-height
- --mdc-outlined-text-field-outline-color
- --mdc-outlined-text-field-input-text-color
- --mat-datepicker-calendar-container-shape
- --mat-sys-body-medium-font
- --mat-sys-body-medium-size
- --mat-sys-surface-container-high
- --mat-sys-on-surface-variant
- --mdc-text-button-label-text-color
- --mat-datepicker-calendar-container-elevation-shadow
- --mat-datepicker-calendar-period-button-icon-color
- --mat-sys-hover-state-layer-opacity
- --mat-datepicker-calendar-date-hover-state-background-color
- --mat-sys-on-surface
- --mat-sys-pressed-state-layer-opacity
- --mat-icon-button-focus-state-layer-opacity
- --mat-form-field-container-vertical-padding
- --mat-form-field-container-height
- --mat-sys-surface-container
- --mdc-outlined-text-field-error-outline-color
- --mdc-outlined-text-field-outline-width
- --mdc-outlined-text-field-error-focus-outline-color
- --mdc-outlined-text-field-error-hover-outline-color

### Paginator / Corners

- --mdc-outlined-text-field-container-shape
- --mat-select-enabled-arrow-color

### Toggle / Switch

- --mat-sys-corner-full
- --mat-switch-label-text-color
- --mat-switch-label-text-size
- --mdc-switch-unselected-icon-color
- --mat-switch-track-outline-color
- --mdc-switch-unselected-track-color
- --mdc-switch-unselected-handle-color
- --mdc-switch-unselected-hover-handle-color
- --mdc-switch-unselected-hover-track-color
- --mdc-switch-unselected-focus-handle-color
- --mdc-switch-unselected-focus-track-color
- --mdc-switch-unselected-pressed-handle-color
- --mdc-switch-unselected-pressed-track-color
- --mdc-switch-selected-icon-color
- --mdc-switch-selected-track-color
- --mdc-switch-selected-handle-color
- --mdc-switch-selected-hover-handle-color
- --mdc-switch-selected-hover-track-color
- --mdc-switch-selected-focus-handle-color
- --mdc-switch-selected-focus-track-color
- --mdc-switch-selected-pressed-handle-color
- --mdc-switch-selected-pressed-track-color
- --mat-standard-button-toggle-shape
- --mat-standard-button-toggle-divider-color
- --mat-standard-button-toggle-selected-state-text-color
- --mat-standard-button-toggle-text-color
- --mat-standard-button-toggle-selected-state-background-color

### Surface Colors

- --mat-sys-on-surface-variant
- --mat-sys-surface-container
- --mat-select-focused-arrow-color
- --mat-sys-on-secondary-container

### Side Navigation

- --mat-menu-item-icon-color

### Prescription Details

- --mh-main-details-container-border-right
- --mh-main-details-container-border-bottom

### Caregiver List

- --mh-secondary-details-container-care-giver-title
- --mh-caregiver-row-border-bottom

### Proposal / Prescription List

- --mh-evf-disc-list-margin
- --mh-evf-disc-list-padding-inline-start

### Spacing

- --mh-spacing-extra-large
- --mh-spacing-larger
- --mh-spacing-large
- --mh-spacing-medium
- --mh-spacing-small
- --mh-spacing-smaller
- --mh-spacing-extra-small
- --mh-spacing-extra-extra-small

### Container

- --mh-prescription-details-container-max-width-s
- --mh-prescription-details-container-max-width-m
- --mh-prescription-details-container-max-width-l

## 🚀 Getting started

1. Install the Web Component you need from npm (see the [table above](#-available-web-component)).
2. Complete the eHealth onboarding (for P2M: including token exchange; for M2M: request the required IAM scopes directly) (see [Prerequisite](#-prerequisite)).
3. Provide the required inputs, in particular the `services` object returning the access and id tokens.
4. Start from the [showcase examples](#showcase) and adapt them to your own stack.

## Visuals

Hereafter, you can get an overview of the web components, once they have been integrated to a web application.

| Listing                                                                                                                                                      | Creation                                                                                                                                                          | Detail                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Listing web component](https://raw.githubusercontent.com/smals-belgium/shared-referral-prescription-webcomponent/refs/heads/master/showcase/list/list.gif) | ![Creation web component](https://raw.githubusercontent.com/smals-belgium/shared-referral-prescription-webcomponent/refs/heads/master/showcase/create/create.gif) | ![Details web component](https://raw.githubusercontent.com/smals-belgium/shared-referral-prescription-webcomponent/refs/heads/master/showcase/details/detail.gif) |

# 🤜🤛 Contributing

The web components are available to the community and can be used and enhanced collaboratively, in accordance with the [licence aggreement](#license).

## Good practices

**Angular Coding Standards:**

1. Naming Conventions:

- Use kebab-case for file and folder names (all lowercase with hyphens between words).
- Use PascalCase for class, interface, and component names.
- Use camelCase for variable and property names.

2. Code Organization:

- Separate files by functionality, using folders for components, services, models, etc.
- Divide files into small coherent pieces to facilitate maintenance.

3. Indentation and Spacing:

- Use 2 or 4 spaces for each level of indentation.
- Use blank lines to separate logical blocks of code.

4. HTML Templates:

- Use kebab-case for attributes in HTML templates.
- Avoid putting too much complex logic in templates; favor TypeScript code for processing.

5. Dependency Management:

- Use npm package management system to handle dependencies.
- Regularly check for updates to dependencies to include bug fixes and new features.

6. ESLint and TSLint Usage:

- Configure tools like ESLint to ensure code consistency and quality by following specified coding rules.

---

**General rules:**

- The source of data should be an authentic source. The data cannot be imported from an internal service from the
  integrator
- The standard format to exchange data is JSON
- No clear-text data (ie. NRN) can be transmitted toward the backend without being pseudonymized
- Unit testing via Jest - 80% of coverage
- https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit
- Only the front end can be changed (no Backend, no EVF change)

## Support

If you need support, contact us via integration-support@ehealth.fgov.be

## Roadmap

The project is still in a development phase.

## Contributions

By submitting any contribution (code, documentation, or otherwise) to this repository,
the contributor **waives any rights of ownership** in the contributed material.

To the extent such waiver is not legally enforceable, the contributor grants to **Smals VZW**
an **irrevocable, perpetual, worldwide, royalty-free assignment and license** to use, modify, sublicense, and distribute the contribution,
such that Smals retains full ownership of the Code and all contributions.

## License

The Code in this repository is subject to the **Smals Web Components and Libraries License (SWCL)**.
By downloading, integrating, or contributing to the Code, you **accept the terms of the License**.

- Short version: see [`LICENSE`](LICENSE.md)
- Full version: see [`/docs/LICENSE-FULL.md`](docs/LICENSE-FULL.md)
