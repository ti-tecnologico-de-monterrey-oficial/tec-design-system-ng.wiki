# Guía de migración a v1.6.0

**Angular 17 ya no está soportado** por lo que puedes seguir la siguiente guía de migración [Angular 17 a 18](https://angular.dev/update-guide?v=17.0-18.0&l=1). 

Recomendamos migrar hasta Angular 20, sin embargo, debes hacerlo una versión a la vez. 

Ningún componente ha sufrido cambios de configuración que rompa la compatibilidad, sin embargo, se removieron los componentes o atributos descontinuados, la siguiente es una lista con los componentes removidos o con atributos descontinuados: 

* Wheel Menu – Componente removido 

* Action menu 

  * isAList 

* Calendar standar 

  * currentDate 

* Generic card 

  * alternative 

* Card button 

  * iconTemplate 

* Checkbox 

  * id – se cambió por la propiedad inputId 

* Container button 

  * setButtonTemplate 

* Date range 

  * label 

  * appearance 

* Date picker 

  * appearance 

* Icon 

  * materialIcon 

  * styleIcon 

  * fontWeight 

* Inner header 

  * subTitle 

* Input 

  * size 

  * id 

* Input phone 

  * defaultLada 

  * appearance 

  * showError 

* Input tags 

  * maxSelectedItems 

* Login 

  * actionHeaders 

* Radial 

  * id – se cambió por la propiedad inputId 

* Switch 

  * id – se cambió por la propiedad inputId 

* Theme 

  * leftIcon 

  * rightIcon 

* Toast 

  * position 

* Top bar 

  * positionButtonMenu 

  * hasLogoutButton 

  * showLang 

  * showUserName 

  * assignmentNotification 

  * logOut 

  * onLangChange 

* TOTP 

  * maxCode 

* User profile 

  * actionHeaders 

## Estilos 

Modifica la importación del archivo de estilos agregando la marca que necesitas (TEC o GED). 

Ejemplo de ruta de importación para TEC: 

`node_modules/@ti-tecnologico-de-monterrey-oficial/ds-ng/assets/styles/mainTEC.min.css`

## Íconos 

Ya no es necesario importar la librería de íconos por lo que debemos remover las siguientes líneas a tu archivo de estilos globales (`src/styles.scss`) 

**Angular 17 **

```
$material-symbols-font-path: 'material-symbols/'; 

@use 'material-symbols/rounded'; 
```

**Angular 18 o superior** 

```
@use 'material-symbols/rounded';
```
