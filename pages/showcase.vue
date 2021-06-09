<template>
    <div ref="container" class="w-screen h-screen flex justify-center items-center">

            <canvas ref="canvas" />
        
    </div>
</template>

<script>
import * as THREE from "three"

import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

export default {

    data: () => ({
        camera: null,
        renderer: null,
        scene: null,
        model: null,
        neck: null,
        waist: null,
        possibleAnims: null,
        mixer: null,
        idle: null,
        currentlyAnimating: false,
        raycaster: null,

    }),

    computed: {
        model_path() {
            return localStorage.getItem("AVATAR_URL")
        }
    },

    methods: {
        init() {
            
            let canvas = this.$refs.canvas
            let container = this.$refs.container

            let backgroundColor = 0xf1f1f1

            this.scene = new THREE.Scene()
            this.scene.background = new THREE.Color(backgroundColor)
            this.scene.fog = new THREE.Fog(backgroundColor, 60, 100)
            
            this.renderer = new THREE.WebGLRenderer({ canvas, antialias: true })
            this.renderer.shadowMap.enabled = true
            this.renderer.setSize(window.innerWidth * 0.75, window.innerHeight * 0.75)
            container.appendChild(this.renderer.domElement)
            
            this.camera = new THREE.PerspectiveCamera(
                75,
                window.innerWidth / window.innerHeight,
                0.1,
                1000
            )

            this.camera.position.z = 30 
            this.camera.position.x = 0
            this.camera.position.y = 0

            const loader = new GLTFLoader()
            loader.load(
                this.model_path,
                (gltf) => {

                    this.model = gltf.scene

                    this.model.traverse(o => {
                        if(o.isBone && o.name === "Neck") {
                            this.neck = o
                        }
                        if(o.isBone && o.name === "Spine") {
                            this.waist = o
                        }
                        if (o.isMesh) {
                            o.castShadow = true;
                            o.receiveShadow = true;
                        }
                    });

                    // Set the models initial scale
                    this.model.scale.set(14,14,14);

                    this.model.position.y = -15;

                    this.scene.add(this.model)

                    this.mixer = new THREE.AnimationMixer(this.model);
                    
                },
                (xhr) => {
                    console.log( ( xhr.loaded / xhr.total * 100 ) + '% loaded' )
                },
                (err) => {
                    console.error(err)
                }

            )

            // Add lights
            let hemiLight = new THREE.HemisphereLight(0xffffff, 0xffffff, 0.61);
            hemiLight.position.set(0, 100, 0);
            // Add hemisphere light to scene
            this.scene.add(hemiLight);

            let d = 9;
            let dirLight = new THREE.DirectionalLight(0xffffff, 0.54);
            dirLight.position.set(-10, 15, 10);
            dirLight.castShadow = true;
            dirLight.shadow.mapSize = new THREE.Vector2(1024, 1024);
            dirLight.shadow.camera.near = 0.1;
            dirLight.shadow.camera.far = 1500;
            dirLight.shadow.camera.left = d * -1;
            dirLight.shadow.camera.right = d;
            dirLight.shadow.camera.top = d;
            dirLight.shadow.camera.bottom = d * -1;
            // Add directional Light to scene
            this.scene.add(dirLight);


            // Floor
            let floorGeometry = new THREE.PlaneGeometry(5000, 5000, 1, 1);
            let floorMaterial = new THREE.MeshPhongMaterial({
                color: 0xeeeeee,
                shininess: 0,
            });

            let floor = new THREE.Mesh(floorGeometry, floorMaterial);
            floor.rotation.x = -0.5 * Math.PI; // This is 90 degrees by the way
            floor.receiveShadow = true;
            floor.position.y = -15;
            this.scene.add(floor);


        },

        animate() {
            this.renderer.render(this.scene, this.camera);
            requestAnimationFrame(this.animate);
        },

        getMousePos(e) {
            return { x: e.clientX, y: e.clientY };
        },

        moveJoint(mouse, joint, degreeLimit) {
            let degrees = this.getMouseDegrees(mouse.x, mouse.y, degreeLimit);
            joint.rotation.y = THREE.Math.degToRad(degrees.x);
            joint.rotation.x = THREE.Math.degToRad(degrees.y);
        },

        getMouseDegrees(x, y, degreeLimit) {
            let dx = 0,
                dy = 0,
                xdiff,
                xPercentage,
                ydiff,
                yPercentage;
            

            let w = { x: window.innerWidth * 0.75, y: window.innerHeight * 0.75};

            // Left (Rotates neck left between 0 and -degreeLimit)
            
            // 1. If cursor is in the left half of screen
            if (x <= w.x / 2) {
                // 2. Get the difference between middle of screen and cursor position
                xdiff = w.x / 2 - x;  
                // 3. Find the percentage of that difference (percentage toward edge of screen)
                xPercentage = (xdiff / (w.x / 2)) * 100;
                // 4. Convert that to a percentage of the maximum rotation we allow for the neck
                dx = ((degreeLimit * xPercentage) / 100) * -1; }
            // Right (Rotates neck right between 0 and degreeLimit)
            if (x >= w.x / 2) {
                xdiff = x - w.x / 2;
                xPercentage = (xdiff / (w.x / 2)) * 100;
                dx = (degreeLimit * xPercentage) / 100;
            }
            // Up (Rotates neck up between 0 and -degreeLimit)
            if (y <= w.y / 2) {
                ydiff = w.y / 2 - y;
                yPercentage = (ydiff / (w.y / 2)) * 100;
                // Note that I cut degreeLimit in half when she looks up
                dy = (((degreeLimit * 0.5) * yPercentage) / 100) * -1;
                }
            
            // Down (Rotates neck down between 0 and degreeLimit)
            if (y >= w.y / 2) {
                ydiff = y - w.y / 2;
                yPercentage = (ydiff / (w.y / 2)) * 100;
                dy = (degreeLimit * yPercentage) / 100;
            }
            return { x: dx, y: dy };
        }

    },

    mounted() {

        window.addEventListener("mousemove", (e) => {
            var mousecoords = this.getMousePos(e)
            if (this.neck && this.waist) {
                this.moveJoint(mousecoords, this.neck, 50);
                this.moveJoint(mousecoords, this.waist, 30);
            }
        })

        this.init()
        this.animate()
    }
    
}
</script>