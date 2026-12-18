> **Estado vigente del marco, 18 de diciembre de 2026.** Núcleo del monismo informacional medido, DOI [10.5281/zenodo.25366327](https://doi.org/10.5281/zenodo.25366327); Pilares v3, DOI [10.5281/zenodo.24973931](https://doi.org/10.5281/zenodo.24973931); pre-registros S_8/Ω_F, DOI 10.5281/zenodo.25361252; D3 v6.2, DOI 10.5281/zenodo.25366547; avance de la teoría, DOI 10.5281/zenodo.25397797. Este repositorio conserva suelo histórico fechado; donde difiera del núcleo vigente, vale el núcleo vigente. Valores retirados: ξ = 8,57 (hoy 0,607 ± 0,033, estipulación declarada), Δ_COD = 0,6829322 (hoy Δ_COD = 0), ley K_i en 350 sistemas (censo 26/17/0; dataset unificado 30, banda defendible 5/30).

FranBot-Mural

Descripción

FranBot-Mural es un bot de Telegram diseñado para la visualización y gestión de información en formato de "mural" interactivo. Forma parte del ecosistema de investigación MIU (Modelos Inteligentes de Uso) liderado por el usuario Jaime393, integrándose con las herramientas de análisis, agentes IA y módulos portables del proyecto.

El bot permite a usuarios organizar, visualizar y explorar información mediante interfaces tipo "mural digital", facilitando la colaboración y el acceso estructurado a datos complejos.

Estructura del Proyecto

FranBot-Mural/
├── README.md                 # Este archivo
├── requirements.txt          # Dependencias de Python
├── config/                   # Archivos de configuración
│   ├── config.yaml
│   └── settings.example.yaml
├── src/
│   ├── bot.py               # Lógica principal del bot de Telegram
│   ├── mural/               # Módulo de gestión de murales
│   │   ├── init.py
│   │   ├── canvas.py        # Lienzo digital del mural
│   │   ├── elements.py      # Elementos del mural (tarjetas, bloques, etc.)
│   │   └── renderer.py      # Renderización y formateo
│   ├── integrations/        # Integraciones con ecosistema MIU
│   │   ├── miu_agents.py    # Conexión con agentes MIU
│   │   └── miu_portable.py  # Integración con módulos portables
│   └── utils/               # Utilidades comunes
├── tests/                    # Suite de pruebas
├── docs/                     # Documentación
│   └── ARCHITECTURE.md       # Arquitectura y diseño
└── docker/                   # Configuración Docker (opcional)

Instalación

Requisitos Previos

Python 3.8+

Credenciales de API de Telegram (token del bot)

Pasos de Instalación

Clone el repositorio
git clone https://github.com/Jaime393/FranBot-Mural.git
cd FranBot-Mural

Cree un entorno virtual
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

Instale las dependencias
pip install -r requirements.txt

Configure las variables de entorno
cp config/settings.example.yaml config/settings.yaml
Edite config/settings.yaml con sus credenciales

Uso

Comandos Principales

| Comando | Descripción |
|---------|------------|
| /start |  |
| /mural |  |
|  |  |

Integración con el Ecosistema MIU

FranBot-Mural se integra con otros componentes del ecosistema MIU:

miu-agents: Comunicación con agentes IA para procesamiento inteligente de información
miu-portable-\*: Módulos portables reutilizables del ecosistema
Grimorio: Acceso a compendio de conocimiento compartido
IFT_\*: Publicaciones y algoritmos basados en Teoría de Fluctuaciones de Información

Configuración de Integraciones

Contribuciones



Las contribuciones son bienvenidas. Por favor:

Fork el repositorio
Cree una rama para su feature (git checkout -b feature/AmazingFeature)
Commit sus cambios (git commit -m 'Add some AmazingFeature')
Push a la rama (git push origin feature/AmazingFeature)
Abra un Pull Request

Licencia

Contacto y Soporte

Autor Principal: Jaime393  
Repositorio: github.com/Jaime393/FranBot-Mural  
Documentación: 

Nota Importante

⚠️ Este README fue generado automáticamente y debe ser revisado y completado por un miembro del equipo MIU. Se han dejado placeholders (``) en lugares donde se requiere información específica del proyecto que debe ser proporcionada manualmente.

Por favor, reemplace todos los placeholders con información precisa antes de publicar este repositorio.

Última actualización de template: 2026-07-10