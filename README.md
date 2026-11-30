# Ex05 Image Carousel
## Date: 1-12-2026

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
```
Carousel.js


import React, { useState, useEffect } from "react";
import "./Carousel.css";

import sun from "./images/sun.jpg";
import mercury from "./images/mercury.jpg";
import venus from "./images/venus.jpg";
import earth from "./images/earth.jpg";
import mars from "./images/mars.jpg";
import jupiter from "./images/jupiter.jpg";
import saturn from "./images/saturn.jpg";
import uranus from "./images/uranus.jpg";
import neptune from "./images/neptune.jpg";


function Carousel() {
  const planets = [
    { name: "SUN", image: sun },
    { name: "MERCURY", image: mercury },
    { name: "VENUS", image: venus },
    { name: "EARTH", image: earth },
    { name: "MARS", image: mars },
    { name: "JUPITER", image: jupiter },
    { name: "SATURN", image: saturn },
    { name: "URANUS", image: uranus },
    { name: "NEPTUNE", image: neptune }

  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex(
      (index) => (index + 1) % planets.length
    );
  };

  const previousImage = () => {
    setCurrentIndex(
      (index) => (index - 1 + planets.length) % planets.length
    );
  };

  useEffect(() => {
    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="carousel-container">
      <div className="carousel">
        <h1>{planets[currentIndex].name}</h1>

        <img
          src={planets[currentIndex].image}
          alt={planets[currentIndex].name}
          className="planet-image"
        />

        <div className="controls">
          <button onClick={previousImage}>❮ Previous</button>
          <button onClick={nextImage}>Next ❯</button>
        </div>

        <p>
          {currentIndex + 1} / {planets.length}
        </p>
      </div>
    </div>
  );
}

export default Carousel;


Carousel.css


* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}
html, body, #root {
  width: 100%;
  height: 100%;
  margin: 0;
  overflow: hidden;
}
.carousel {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-around;
  align-items: center;
  padding: 5px;
}

.carousel p {
  color: white;
  font-size: 16px;
  margin: 5px 0;
}

.carousel-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #001f5b, #005bea, #00c6ff);
  padding: 20px;
}

.carousel {
  width: 700px;
  max-width: 100%;
  padding: 30px;
  text-align: center;
  background: rgba(0, 20, 70, 0.75);
  border: 2px solid #63d8ff;
  border-radius: 20px;
  box-shadow: 0 0 25px #00bfff;
}

.carousel h1 {
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 4px;
  margin-bottom: 25px;
  text-shadow: 0 0 12px #00cfff;
}

.planet-image {
  width: 80vw;
  height: 50vh;
  max-width: 600px;
  max-height: 65vh;
  object-fit: contain;
  display: block;
}

.controls {
  margin-top: 25px;
  display: flex;
  justify-content: center;
  gap: 20px;
}

.controls button {
  padding: 12px 25px;
  background: #008cff;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
}

.controls button:hover {
  background: #00cfff;
  color: #00143d;
}

.carousel p {
  color: white;
  font-size: 18px;
  margin-top: 20px;
}


App.js


import React from "react";
import Carousel from "./Carousel";

function App() {
  return <Carousel />;
}

export default App;



```

## OUTPUT
![alt text](<Screenshot 2026-12-01 005802.png>)
![alt text](<Screenshot 2026-12-01 005823.png>)
![alt text](<Screenshot 2026-12-01 005829.png>)
![alt text](<Screenshot 2026-12-01 005848.png>)
![alt text](<Screenshot 2026-12-01 005840.png>)
![alt text](<Screenshot 2026-12-01 005908.png>)
![alt text](<Screenshot 2026-12-01 005900.png>)
![alt text](<Screenshot 2026-12-01 005927.png>)
![alt text](<Screenshot 2026-12-01 005918.png>)

## RESULT
The program for creating Image Carousel using React is executed successfully.
