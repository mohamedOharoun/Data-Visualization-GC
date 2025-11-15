# Visualización de Población y Espacios con un grado de protección en Gran Canaria

## Autor
Mohamed O. Haroun Zarkik

Una visualización interactiva en 3D de la evolución de la población en los municipios de Gran Canaria desde 1998 hasta 2024, construida con Three.js. Asimismo, se superpone los datos de población con los espacios con algún tipo de protección ambiental en la isla.
En este ![enlace](https://codesandbox.io/p/sandbox/ig2526-s8-forked-m62j27) se podrá ver el código del proyecto.

## Características

- **Mapa 3D interactivo** de Gran Canaria con todos sus municipios
- **Visualización temporal** de datos de población (1998-2024)
- **Escala de color logarítmica** para representar diferencias poblacionales
- **Capa de espacios naturales protegidos** superpuesta
- **Animación automática** que recorre los años
- **Controles de cámara orbital** para explorar el mapa

## Tecnologías

- **Three.js (r128)**: Renderizado 3D
- **OrbitControls**: Interacción con la cámara
- **GeoJSON**: Geometrías de municipios y parques
- **CSV**: Datos demográficos
- **QGIS**: Aplicación que permite transformar los datos geográficos desde el formato .shp a .geojson para su uso.

## Estructura de Archivos

```
proyecto/
├── index.html
├── main.js
├── municipios_gc.geojson    # Geometrías de municipios
├── eennpp_gc.geojson         # Espacios naturales protegidos
└── poblacion_gc.csv          # Datos de población por año
```

## Fuentes de datos
- Los datos de los límites municipales se han obtenido del ![SITCAN](https://opendata.sitcan.es/dataset/islas-y-municipios/resource/c2d1d0df-2cfb-48e2-a42d-0a8196e423fc).
- Los datos relacionados con la superficie que ocupan los espacios protegidos se han obtenido también del ![SITCAN](https://opendata.sitcan.es/dataset/espacios-naturales-protegidos-de-canarias)
- Los datos de población se han obtenido del ![ISTAC](https://www3.gobiernodecanarias.org/istac/statistical-visualizer/visualizer/data.html?resourceType=dataset&agencyId=ISTAC&resourceId=E30245A_000002&version=~latest#visualization/table)

## Formato de Datos

### CSV de Población
El archivo `poblacion_gc.csv` debe tener el siguiente formato:

```csv
Municipio,1998,2000,2002,2004,...,2024
Agaete,5234,5421,5580,5692,...,6123
Artenara,1234,1198,1156,1089,...,1023
Las Palmas de Gran Canaria,354863,371000,377203,383308,...,381847
```

### GeoJSON de Municipios
Los archivos GeoJSON deben contener polígonos con coordenadas lon/lat:

```json
{
  "type": "FeatureCollection",
  "features": [{
    "type": "Feature",
    "properties": {
      "municipio": "Santa Brígida"
    },
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[-15.6, 28.0], ...]]
    }
  }]
}
```

## Configuración Inicial

### Variables Globales y Años

```javascript
let scene, camera, renderer, controls;
let municipalityMeshes = [];
const populationData = {};

const years = [
  "1998", "2000", "2002", "2004", "2006", "2008",
  "2010", "2012", "2014", "2016", "2018", "2020",
  "2022", "2024"
];
```

### Bounding Box de Gran Canaria

```javascript
const minlon = -15.8;
const maxlon = -15.35;
const minlat = 27.7;
const maxlat = 28.2;

const mapsx = 10;
const mapsy = (mapsx * (maxlat - minlat)) / (maxlon - minlon);
```

### Esquema de Colores

```javascript
const colorMin = new THREE.Color(0xffffff);      // Blanco (baja población)
const colorMax = new THREE.Color(0xb71c1c);      // Rojo oscuro (alta población)
const colorNoData = new THREE.Color(0xaaaaaa);   // Gris (sin datos)
const colorParks = new THREE.Color(0x4caf50);    // Verde (parques)
const colorBackground = new THREE.Color(0xddeeff); // Azul cielo (fondo)

const minLogPop = Math.log10(1000);   // 1k habitantes
const maxLogPop = Math.log10(400000); // 400k habitantes
```

## Funciones Principales

### 1. Inicialización de la Escena

```javascript
function init() {
  scene = new THREE.Scene();
  scene.background = colorBackground;

  camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  );
  camera.position.set(0, 0, 8);

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.getElementById("app").appendChild(renderer.domElement);
```

### 2. Normalización de Strings

Esta función elimina tildes y acentos para comparar nombres correctamente:

```javascript
function normalizeString(str) {
  if (!str) return "";
  return str
    .toLowerCase()
    .normalize("NFD") // Separa tildes de letras
    .replace(/[\u0300-\u036f]/g, ""); // Elimina marcas diacríticas
}
```

**Ejemplo**: `"Santa Brígida"` → `"santa brigida"`

### 3. Carga de Datos CSV

#### Parseo del CSV

```javascript
function parseCSV(text) {
  const lines = text.split(/\r?\n/);
  const headers = lines[0].split(",").map((h) => h.trim());
  
  for (let i = 1; i < lines.length; i++) {
    const line = lines[i].trim();
    if (!line) continue;
    
    const values = line.split(",");
    const entry = {};
    const municipioName = normalizeString(values[0].trim());
```

#### Almacenamiento de datos

```javascript
    for (let j = 1; j < headers.length; j++) {
      entry[headers[j]] = parseFloat(values[j]);
    }
    
    populationData[municipioName] = entry;
  }
}
```

**Resultado**: 
```javascript
{
  "las palmas de gran canaria": {
    "1998": 354863,
    "2000": 371000,
    ...
  }
}
```

### 4. Renderizado de GeoJSON

#### Procesamiento de geometrías

```javascript
function drawGeoJSON(geojson, material, altitude, isMunicipality) {
  geojson.features.forEach((feature) => {
    const geometryType = feature.geometry.type;
    const coordinates = feature.geometry.coordinates;

    let polygons = [];
    if (geometryType === "Polygon") {
      polygons = [coordinates];
    } else if (geometryType === "MultiPolygon") {
      polygons = coordinates;
    }
```

#### Creación de formas 3D

```javascript
    polygons.forEach((polygonCoords) => {
      const points = polygonCoords[0];
      const shape = new THREE.Shape();
      
      points.forEach((point, i) => {
        const lon = point[0];
        const lat = point[1];
        
        const x = Map2Range(lon, minlon, maxlon, -mapsx / 2, mapsx / 2);
        const y = Map2Range(lat, minlat, maxlat, -mapsy / 2, mapsy / 2);
        
        if (i === 0) shape.moveTo(x, y);
        else shape.lineTo(x, y);
      });
```

#### Extrusión y mesh

```javascript
      const geometry = new THREE.ExtrudeGeometry([shape], {
        depth: 0.05,
        bevelEnabled: false,
      });

      const mesh = new THREE.Mesh(geometry, material.clone());
      mesh.position.z = altitude;
      scene.add(mesh);
```

#### Vinculación de datos

```javascript
      if (isMunicipality) {
        let geoJsonName = normalizeString(feature.properties.municipio);
        
        // Parche para nombres largos
        if (geoJsonName === "santa maria de guia de gran canaria") {
          geoJsonName = "santa maria de guia";
        }
        
        mesh.userData.name = geoJsonName;
        mesh.userData.popData = populationData[geoJsonName] || {};
        municipalityMeshes.push(mesh);
      }
```

### 5. Sistema de Capas

```javascript
async function loadData() {
  // Capa 1: Municipios (opacos, z=0.0)
  const matMunicipios = new THREE.MeshStandardMaterial({
    color: colorNoData,
    transparent: false,
    side: THREE.DoubleSide,
  });
  drawGeoJSON(geojsonMunicipios, matMunicipios, 0.0, true);

  // Capa 2: Parques (transparentes, z=0.1)
  const matProtegidas = new THREE.MeshStandardMaterial({
    color: colorParks,
    transparent: true,
    opacity: 0.35,
    side: THREE.DoubleSide,
  });
  drawGeoJSON(geojsonProtegidas, matProtegidas, 0.1, false);
}
```

### 6. Actualización de Colores

```javascript
function updateVisualization(yearIndex) {
  const year = years[yearIndex];
  document.getElementById("yearLabel").textContent = year;

  municipalityMeshes.forEach((mesh) => {
    const pop = mesh.userData.popData[year];

    if (pop !== undefined && !isNaN(pop) && pop > 0) {
      const color = getColorFromPopulation(pop);
      mesh.material.color.set(color);
    } else {
      mesh.material.color.set(colorNoData);
    }
  });
}
```

### 7. Escala Logarítmica de Color

```javascript
function getColorFromPopulation(pop) {
  // Escala logarítmica para mejor visualización
  const logPop = Math.log10(pop);
  
  // Normalizar al rango 0-1
  const t = THREE.MathUtils.inverseLerp(minLogPop, maxLogPop, logPop);
  
  // Interpolar entre blanco y rojo
  const color = new THREE.Color().lerpColors(colorMin, colorMax, t);
  return color;
}
```

**Por qué logarítmico?** Las Palmas tiene ~380k habitantes mientras que Artenara tiene ~1k. Una escala lineal haría invisibles las diferencias en municipios pequeños.

### 8. Interfaz de Usuario

#### Creación del slider

```javascript
function setupUI() {
  const uiContainer = document.createElement("div");
  uiContainer.style.cssText = `
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(0, 0, 0, 0.7);
    padding: 15px 25px;
    border-radius: 10px;
    z-index: 10;
  `;
```

#### Control del slider

```javascript
  const slider = document.createElement("input");
  slider.type = "range";
  slider.min = "0";
  slider.max = years.length - 1;
  slider.value = years.length - 1;
  
  slider.addEventListener("input", (e) => {
    clearInterval(yearTimer); // Detiene animación
    updateVisualization(e.target.value);
  });
```

### 9. Animación Automática

```javascript
function startTimer() {
  clearInterval(yearTimer);
  yearTimer = setInterval(advanceYear, 2000); // Cada 2 segundos
}

function advanceYear() {
  const slider = document.getElementById("yearSlider");
  let currentIndex = parseInt(slider.value);
  currentIndex = (currentIndex + 1) % years.length; // Loop circular
  slider.value = currentIndex;
  updateVisualization(currentIndex);
}
```

### 10. Utilidades

#### Mapeo de coordenadas

```javascript
function Map2Range(val, vmin, vmax, dmin, dmax) {
  let t = (val - vmin) / (vmax - vmin);
  return dmin + t * (dmax - dmin);
}
```

Convierte coordenadas geográficas (lon/lat) a coordenadas de la escena 3D.

### Nombres con tildes no coinciden
La función `normalizeString()` maneja automáticamente este problema convirtiendo, por ejemplo, "Santa Brígida" a "santa brigida".
```javascript
function normalizeString(str) {
  if (!str) return "";
  return str
    .toLowerCase()
    .normalize("NFD") // Separa las tildes de las letras (ej: 'é' -> 'e' + '´')
    .replace(/[\u0300-\u036f]/g, "");
}
```

## Controles

- **Click izquierdo + arrastrar**: Rotar cámara
- **Rueda del ratón**: Zoom
- **Click derecho + arrastrar**: Pan (desplazamiento)
- **Slider**: Seleccionar año manualmente
- **Animación automática**: Se ejecuta cada 2 segundos

## Interpretación Visual

| Color | Población |
|-------|-----------|
| ⬜ Blanco | < 10,000 habitantes |
| 🟨 Amarillo | ~30,000 habitantes |
| 🟧 Naranja | ~100,000 habitantes |
| 🟥 Rojo oscuro | > 300,000 habitantes |
| ⬛ Gris | Sin datos disponibles |
| 🟩 Verde | Espacios naturales protegidos |

La capa Verde está superpuesta sobre el mapa, tiene una opacidad de 0.35 para permitir visualizar la información de la población.

### Resultado final
Se puede comprobar que las zonas oeste y norte de la isla son las que tienen mayor espacio ocupado por los parques naturales con alguna especie de protección. Asimismo, son las localidades que más sufren del envejecimiento y despoblación, Esto conlleva un doble reto: 
1. Dinamizar las zonas que son menos accesibles geográficamente y no tienen tanto tirón turístico.
2. Hacerlo sin afectar a estos espacios valiosos.

https://github.com/user-attachments/assets/039cb966-9e65-4b06-8054-52c9a224aeb0
