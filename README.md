# mediaLab3 – AR Space Station

> **Option A** – Complex 3D model built with Three.js, integrated into the AR.js laboratory sample.

---

## Overview

This project displays an animated **Space Station** 3D model in Augmented Reality when the camera detects the **HIRO** marker. The model is constructed entirely in code using Three.js geometry primitives – no external model files required.

## Features

The Space Station consists of **11 distinct structural components**:

| # | Component | Description |
|---|-----------|-------------|
| 1 | **Central Hub** | Large sphere with an equatorial band ring |
| 2 | **Horizontal Spine** | Long cylinder connecting all modules |
| 3 | **Vertical Docking Spine** | Vertical cylinder for top/bottom ports |
| 4 | **Rotating Habitat Ring** | Torus with 6 spokes – continuously rotates |
| 5 | **Solar Panel Arrays** | 3 panels per side (left & right), slowly rotate |
| 6 | **Docking Ports** | 4 ports (top, bottom, left, right) with glowing collars |
| 7 | **Habitat Modules** | Two pressurised modules with porthole windows |
| 8 | **Communication Antenna** | Rotating dish + 2 side rods on the top docking port |
| 9 | **Thruster Pods** | 4 engine pods with glowing nozzles around the ring |
| 10 | **Observation Cupola** | Transparent dome on the front of the hub |
| 11 | **Status LEDs** | 4 blinking coloured running lights |

---

## 🛠 How to Run

### Requirements
- An HTTPS server (camera access requires SSL)
- A printed or displayed **HIRO** marker ([download here](https://jeromeetienne.github.io/AR.js/data/images/HIRO.jpg))
- A device with a webcam

### Quick setup with Node.js HTTPS dev server

```bash
# Install a local SSL server
npm install -g local-ssl-proxy http-server

# Serve files
cd src/
http-server -p 8080

# In another terminal, proxy to HTTPS
local-ssl-proxy --source 8443 --target 8080
```

Then open: `https://localhost:8443`  
Accept the self-signed certificate warning.

### Apache / Raspberry Pi
Follow the [Apache SSL guide](https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md) and copy the `src/` folder to `/var/www/html/`.

---

## 🌐 Browser Compatibility

| Browser | Version | OS | Result |
|---------|---------|-----|--------|
| **Google Chrome** | 121.0.6167.160 | Windows 11 | Works |
| **Mozilla Firefox** | 123.0 | Windows 11 | Works |
| **Microsoft Edge** | 121.0.2277.128 | Windows 11 | Works |

> Note: All browsers require HTTPS and camera permission grant.

---

## 📁 Project Structure

```
mediaLab3/
├── README.md
└── src/
    ├── index.html            ← Main AR application (Option A)
    ├── css/
    │   └── index.css
    ├── data/
    │   ├── camera_para.dat   ← AR camera calibration
    │   └── hiro.patt         ← HIRO marker pattern
    ├── js/
    │   ├── three.js
    │   ├── ar.js
    │   └── ...
    ├── jsartoolkit5/
    │   └── ...
    └── threex/
        └── ...
```

---

## Git Branches

- **`master`** – stable, merged final version
- **`develop`** – feature development branch

---

## Libraries

- [AR.js](https://github.com/jeromeetienne/AR.js/) by Jerome Etienne
- [Three.js](https://threejs.org/)
- [stemkoski AR-Examples](https://github.com/stemkoski/AR-Examples)
