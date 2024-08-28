# Versión 1.0.1

### Nuevos componentes:

#### [Grades](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-grades--documentation)

##### Inputs
- grades

##### Outputs
- closeGrades

---

#### [Access to external link](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-external-link--documentation)

##### Inputs
- title
- subtitle

##### Outputs
- onClose
- menuEvent
- footerEvent

---

#### [Account statement](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-account-statement--documentation)

##### Inputs
- title
- progressCircleTitle
- labelPrimary
- labelSecondary
- totalCount
- counter
- progressTitle
- formatDates
- paymentDeadline
- cutOffDate
- paymentDeadlineLabel
- cutOffDateLabel
- payButtonLabel
- backButtonLabel
- modalTitle
- modalSubtitle
- modalRestLabel
- modalOtherAmountLabel
- modalPrimaryButtonLabel
- errorMessage

##### Outputs
- closeEvent
- backEvent
- payEvent

---

#### [Web templates](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-web-templates--documentation)

##### Inputs
- isFullScreen
- titleScreen
- subTitleScreen
- 
- 
- 

##### Outputs
- closeEvent
- backEvent
- payEvent

 = input<boolean>(false);
  = input<string>();
  = input<string>();
  template = input<IBmbTemplateName>('full-width-card');
  titleMainSlot = input<string>();
  titleAsideSlot = input<string>();

  // top bar inputs
  topBarPositionButtonMenu = input<IPositionButtonMenu>('left');
  topBarUserInformation = input<IUserInformation | null>(null);
  topBarHasLogoutButton = input<boolean>(true);
  topBarImage = input<string>('assets/images/tec-logo.svg');
  topBarMobileImage = input<string>('assets/images/tec-logo-mob.svg');
  topBarAppName = input<string>('');
  topBarAppSubTitle = input<string>('');
  topBarShowLang = input<boolean>(false);
  topBarLang = input<string>('es');
  topBarMitec = input<boolean>(false);
  topBarAssignmentNotification = input<number>(0);
  topBarAlertNotification = input<number>(0);

  topBarLogOut = output<any>();
  topBarOnLangChange = output<string>();

  // side bar inputs
  sideBarElements = input<SidebarElement[][]>([]);
  sideBarTitle = input<string>('');

---
Componentes actualizados:
#### [Toast](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-toast--documentation)
#### [Modal](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-modal--documentation)
#### [Badge](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-badge--documentation)
#### [Drawer overlay](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-drawer-overlay--documentation)
---

# Versión 0.6.0

### Nuevos componentes:

#### [Drawer overlay](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-drawer-overlay--documentation)

Este componente es el reemplazo para [Wheel menu](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-wheel-menu-deprecated--documentation).

##### Inputs
- menu
- title
- dataSearch
- tabs
- appServices

---

#### [Login onbording](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-login-onboarding--documentation)

##### Output

- handleRequest

---

#### [Push notification](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-push-notification--documentation)

##### Inputs

- title
- subtitle
- content
- icon
- type
- isFullColor
- delay
- date
- appName
- appIcon
- media
- userName
- userAvatar
- userMail

##### Output

- actions
- dontAskAgainEvent

---

#### [Tooltip](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-tooltip--documentation)

- title
- text
- align
- justify

---

### Componentes actualizados:

#### [Frequent app selector](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-frequent-apps-selector--documentation)

Nueva propepiedad `layout`.

---

#### [Inner header](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-inner-header--documentation)

Se agregó soporte para `ng-content`.

---

#### [Interactive icon](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-interactive-icon--documentation)

Nueva propepiedad `layout`.

---

#### [Media card](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-media-card--documentation)

Se agregó un nuevo `type` `auto_detail` y las propiedades `date`, `userName` y `userImage`.

---

#### [Modal](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-modal--documentation)

Se actualizó la implementación

---

#### [Paginator](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-paginator--documentation)

Se actualizaron los estilos

---

#### [Progress bar](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-progress-bar--documentation)

Se actualizaron y agregaron las siguientes propiedades: `type`, `simple`, `totalCount`, `counter`, `title`, `appearance`, `textLink`, `href` y `target`

---

#### [Pull wedge](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-pull-wedge--documentation)

Se actualizó la implementación

---

#### [Student activity card](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-student-activity-card--documentation)

Se actualizó la implementación y la actualización contiene **braking changes**.

---

#### [Tag](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/micro-componentes-tag--documentation)

Se actualizaron los estilos

---

#### [Table](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-table--documentation)

Se actualizó la implementación

---

#### [User summary](https://develop--65c3b4d1f966b98bb1f4e774.chromatic.com/?path=/docs/macro-componentes-user-summary--documentation)

Se actualizó la implementación