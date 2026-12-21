CHETAN RACING GAME - 9 LOW-POLY 3D VEHICLE MODELS

Files are individual GLB models for use in Three.js / HTML JavaScript. These are original stylized low-poly approximations inspired by the vehicle categories and colors in the reference images, not exact manufacturer models.

Vehicle forward direction: +X. Approximate car dimensions: 4.35 x 1.9 units. Truck dimensions are larger. Models use separate meshes/materials for body, glass, wheels and details.

Three.js loading example:
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
const loader = new GLTFLoader();
loader.load('models/01_Red_Mustang_GT.glb', gltf => scene.add(gltf.scene));
