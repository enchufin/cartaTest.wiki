## Arquitectura Clave
```javascript
src/
├── data/
│ ├── carta.json //➞ Estructura de grupos, secciones e items
│ └── traducciones.json //➞ Traducciones anidadas (es/en)
├── hooks/
│ └── useCarta.js //➞ Hook central para obtener datos + traducciones
├── contexts/
│ └── IdiomaContext.jsx //➞ Proveedor de idioma y función traduce
└── componentes/
├── NavPrincipal.jsx //➞ Navegación entre grupos
├── Grupo.jsx //➞ Muestra secciones de un grupo
├── Seccion.jsx //➞ Lista items de una sección
└── Item.jsx //➞ Detalle de cada ítem (nombre, precio, descripción)
```

## Errores y Soluciones

### 1. **Claves Duplicadas en React (`key={[object Object]}`)**
- **Causa:** Usar objetos como keys en `.map()`.
- **Solución:**
  ```jsx
  // ❌ Incorrecto (item era un objeto)
  {items.map(item => <Item key={item} />)}
  
  // ✅ Correcto (usar item.id como string)
  {items.map(item => <Item key={item.id} itemId={item.id} />)}
  ```
### 2. Traducciones Fallidas Mostrando items.X.descripcion

- **Causa:** Estructura incorrecta en traducciones.json (objetos anidados en lugar de strings). Función traduce no manejaba valores vacíos correctamente.

- **Solución:**
  ```javascript
   // traducciones.json (estructura corregida)
   {
     "items": {
       "coca_cola": {
         "nombre": "Coca Cola",
           "descripcion": "" // String vacío directo
        }
      }
   }
  ```

   ```javascript
       // IdiomaProvider.jsx (lógica mejorada)
       const traduce = (key) => {
          // ... 
       return typeof resultado === 'object' ? resultado[idiomaActual] || '' : resultado;
       };
   ```

### 3. Importaciones Incorrectas (Cannot find module)

- **Causa:** 

  - Alias mal configurados en Vite.

  - Archivos index.js con exports inconsistentes.

- **Solución:**

     ```javascript
      // vite.config.js
     resolve: {
       alias: {
         '@componentes': path.resolve(__dirname, './src/componentes'),
         '@hooks': path.resolve(__dirname, './src/hooks')
       }
    }
    ```

### 4. Estado de Idioma No Actualizaba Componentes

- **Causa:**  El SelectorIdioma no estaba conectado al contexto.


- **Solución:**

  ```jsx
    const SelectorIdioma = () => {
      const { cambioDeIdioma } = useIdioma(); // Conectado al contexto
      // ...
     };
  ```

## Notas

### 1. Estructura de JSONs:

 - Mantener consistencia entre carta.json y traducciones.json.

 - Usar strings vacíos ("") en lugar de objetos para valores nulos.

### 2. Claves Únicas en React:

  - Siempre usar identificadores únicos (ej: id) como key en listas.

### 3. Flujo de Traducciones:
 ```mermaid
      graph LR
      A[traducciones.json] --> B(IdiomaProvider)
      B --> C(useCarta)
      C --> D[Componentes]
      D -->|actualiza idioma| B
  ```

### 4. Validación de Datos:

  - Usar operadores de opcionalidad (?.) y fallbacks (|| '').

  - Implementar checks en funciones críticas:

     ```javascript
     const item = useItem('coca_cola');
     if (!item?.descripcion) return null; // Evita renderizar descripción vacía
     ```
## Diagrama de Flujo de Datos
```mermaid
graph TD
    JSON[carta.json] --> useCarta
    useCarta --> NavPrincipal
    useCarta --> Grupo
    Grupo --> Seccion
    Seccion --> Item
    traducciones.json --> IdiomaProvider
    IdiomaProvider --> useCarta
    Item -->|Muestra| Precio/Descripción
```

## Anexo
### Modificación de texto Precio hardcodeado para aplicar la traducción
 ```javascript
 import { useIdioma } from '@contexts/IdiomaContext'; // Añadimos la importación del hook del context
  ...
 const Item = ({ itemId }) => {
  const { traduce } = useIdioma(); // Obtenemos la función de traducción
   ...
  return (
   ... 
      <p>
        {traduce('menu.precio')}: {item.precio?.toFixed(2)}€ {/* el path del JSON en un string */}
      </p>
   ... 
  )
``` 
### Separar el Hook useIdioma del Context

#### Arquitectura de Archivos
```javascript
src/
├── hooks/
│ ├── index.js //➞ Punto de entrada único para los hooks
│ ├── useCarta.js //➞ Hook de datos de la carta
│ └── useIdioma.js //➞ Hook del contexto de idioma
└── contexts/
└── IdiomaContext.jsx //➞ Proveedor del contexto
```

#### 1.  Separamos el hook del Context
 
  ```jsx
  // src/hooks/useIdioma.js
  import { useContext } from 'react';
  import { IdiomaContext } from '@contexts/IdiomaContext';

  export const useIdioma = () => {
    const context = useContext(IdiomaContext);
  
    if (!context) {
      throw new Error('useIdioma debe usarse dentro de un IdiomaProvider');
    }
  
    return context; // Retorna { idiomaActual, traduce, cambioDeIdioma }
  };
  export default useIdioma;
  ``` 
#### 2. Creamos un index.js para centralizar los hooks
 ```jsx
 export { default as useCarta } from './useCarta';
 export { default as useIdioma } from './useIdioma';
 ```
#### 3. Correccion de rutas en useCarta y resto de componentes 
  ```jsx
     //useCarta.js
     import { useIdioma } from '@hooks'; // Nueva ruta con alias
      
     // Componente cualquiera
     import { useIdioma, useCarta } from '@hooks';
  ```

```mermaid
graph LR
    A[Componentes] --> B[hooks/index.js]
    B --> C[useCarta.js]
    B --> D[useIdioma.js]
    D --> E[contexts/IdiomaContext.jsx]
```