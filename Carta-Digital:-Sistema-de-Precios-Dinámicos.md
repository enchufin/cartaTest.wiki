## Objetivos

- Precios **fijos**, **variables** y por **formato** (ej: copa/botella).
- Traducciones integradas.
- Escalabilidad para nuevos tipos de precios.

```bash
src/
├── data/
│   ├── carta.json          # Estructura de grupos/secciones/items
│   ├── precios.json        # Lógica de precios (tipos y valores)
│   └── traducciones.json   # Textos traducidos
├── hooks/
│   ├── useCarta.js         # Acceso a datos de la carta
│   └── usePrecio.js        # Lógica de precios + traducciones
└── componentes/
    └── PrecioItem.jsx      # Renderizado dinámico de precios
```

## 1. Estructura de precios.json
Organización por jerarquía grupo → sección → ítem con tipos específicos.

Esquema:
```javascript
{
  "grupoId": {
    "seccionId": {
      "itemId": {
        "tipo": "fijo" | "variable" | "formato",
        "precio": number | "S.M.",  // Solo para 'fijo' y 'variable'
        "formato": [                // Solo para 'formato'
          { "id": string, "precio": number }
        ]
      }
    }
  }
}
```

Ejemplo:
```javascript
 "comidas": {
   "calientes": {
     "pizza": {
        "tipo": "fijo",
        "precio": 8.00
      },
      "merluza": {
         "tipo": "variable",
         "precio": "S.M."
      } }
 },
 "bebidas":{
   "wiskies":{
      "jb": {
         "tipo": "formato",
         "formato": [
            { "id": "chupito", "precio": 3.50 },
            { "id": "copa", "precio": 4.00 },
            { "id": "combinado", "precio": 7.00 }
           ]
       } }
 }
```
## 2. Hook usePrecio.js
Gestiona la obtención y el formateo de los precios.

Funcionalidades:
- Traduce textos usando traducciones.json.

- Formatea precios según el tipo (fijo, variable, formato).

Código Clave:
```javascript
const getPrecio = (grupoId, seccionId, itemId) => {
  const precioData = precios?.[grupoId]?.[seccionId]?.[itemId];
  
  switch (precioData.tipo) {
    case 'fijo':
      return `${precioData.precio.toFixed(2)}€`;
    case 'variable':
      return traduce('variable.nombre'); // "Según Mercado"
    case 'formato':
      return precioData.formato.map(f => ({
        nombre: traduce(`formato.${f.id}.nombre`),
        precio: `${f.precio.toFixed(2)}€`
      }));
  }
};
```
### Notas:
Uso de la propiedad `raw` en el hook `usePrecio.js`:

Se incluye para mantener el valor numérico original del precio sin formatear, y tiene dos propósitos clave:

1. Conservar el dato original para cálculos futuros
2. Separar presentación de datos

ejemplo:
```jsx
// Supongamos que raw = 8.00
const aplicarDescuento = (precioRaw, descuento) => precioRaw * (1 - descuento);
aplicarDescuento(precio.raw, 0.2); // 6.40
```
```jsx
return {
  tipo: 'fijo',
  valor: `${precioData.precio.toFixed(2)}€`, // Para mostrar (ej: "8.00€")
  raw: precioData.precio                     // Para cálculos (ej: 8.00)
};
```
```jsx
precioData.formato.map(f => ({
  nombre: traduce(`formato.${f.id}.nombre`),
  precio: `${f.precio.toFixed(2)}€`, // Para UI
  raw: f.precio                      // Para cálculos
}))
```

## 3. Componente PrecioItem.jsx
Presenta los precios según su tipo, usando el paso de props grupoId, seccionId e itemId. Por lo que es necesario **modificar el resto de componentes** para ir heredando los ID de grupo, sección e item. Uso de props 

Flujo de Renderizado:
```jsx
const PrecioItem = ({ grupoId, seccionId, itemId }) => {
  const { getPrecio } = usePrecio();
  const precio = getPrecio(grupoId, seccionId, itemId);

  return (
    <div className="precio-item">
      {precio.tipo === 'fijo' && <span>{precio.valor}</span>}
      {precio.tipo === 'variable' && <span>{precio.valor}</span>}
      {precio.tipo === 'formato' && (
        <div className="formatos">
          {precio.formatos.map((formato) => (
            <div key={formato.id}>
              <span>{formato.nombre}</span>
              <span>{formato.precio}</span>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};
```

## Uso de Props para enrutar en precios.json
Para evitar búsquedas costosas con las que ubicar el precio de cada item y no tener que recorrer arrays, decido ir pasando las ID a medida que las obtengo

**1. Flujo Explícito y Predecible:**

 - Los componentes padre (Grupo y Seccion) ya conocen su grupoId y seccionId. Pasarlos como props a los hijos (Item y PrecioItem) es natural y directo.

**2. Eficiencia:**

 - Evitas cálculos costosos (como buscar en arrays) para obtener grupoId y seccionId, ya que estos ya están disponibles en los componentes padres.

**3. Coherencia con los JSONs:** 

 - Los precios en precios.json dependen de la jerarquía grupo → sección → ítem. Al pasar estos IDs como props, reflejas fielmente la estructura de los datos.

**4. Mantenibilidad:**

 - Si en un futuro cambia la estructura de la carta (ej: nuevos grupos o secciones), solo debes ajustar las props en los componentes afectados, sin tocar lógica de estado.


```mermaid
graph TD
  Grupo -->|pasa grupoId| Seccion
  Seccion -->|pasa grupoId + seccionId| Item
  Item -->|pasa grupoId + seccionId| PrecioItem
```