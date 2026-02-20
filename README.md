<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Internship Task 1 - Level 3</title>
    <style>
        /* Pastel color scheme */
        :root {
            --pastel-pink: #ffd6e0;
            --pastel-purple: #e2d1f9;
            --pastel-blue: #c4f1f9;
            --pastel-green: #d0f4de;
            --pastel-yellow: #fcf6bd;
            --pastel-lavender: #e0bbe4;
            --text-color: #5a5a5a;
        }

        body {
            font-family: 'Arial', sans-serif;
            background-color: var(--pastel-pink);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        h1 {
            color: #8a6d8e;
            text-align: center;
            margin-bottom: 30px;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1);
        }

        .gallery-container {
            width: 90%;
            max-width: 1000px;
            background-color: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        /* Slideshow styles */
        .slideshow {
            position: relative;
            width: 100%;
            height: 400px;
            overflow: hidden;
            border-radius: 10px;
            margin-bottom: 20px;
            background-color: var(--pastel-blue);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .slide {
            position: absolute;
            width: 100%;
            height: 100%;
            opacity: 0;
            transition: opacity 1s ease-in-out;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .slide.active {
            opacity: 1;
        }

        .slide img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.2);
        }

        .slide-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: rgba(255, 255, 255, 0.8);
            padding: 10px;
            text-align: center;
            font-weight: bold;
            color: var(--text-color);
        }

        /* Thumbnail gallery */
        .thumbnail-gallery {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            padding: 10px;
            background-color: var(--pastel-yellow);
            border-radius: 10px;
        }

        .thumbnail {
            width: 100px;
            height: 100px;
            object-fit: cover;
            border-radius: 5px;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            border: 3px solid white;
        }

        .thumbnail:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        /* Modal for enlarged image */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            overflow: auto;
            animation: fadeIn 0.3s;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        .modal-content {
            margin: auto;
            display: block;
            max-width: 90%;
            max-height: 90%;
            margin-top: 50px;
            animation: zoomIn 0.3s;
        }

        @keyframes zoomIn {
            from {
                transform: scale(0.5);
            }

            to {
                transform: scale(1);
            }
        }

        .close {
            position: absolute;
            top: 20px;
            right: 35px;
            color: white;
            font-size: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: color 0.3s;
        }

        .close:hover {
            color: var(--pastel-green);
        }

        /* Controls */
        .controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }

        .control-btn {
            background-color: var(--pastel-purple);
            border: none;
            padding: 10px 20px;
            border-radius: 30px;
            cursor: pointer;
            font-weight: bold;
            color: var(--text-color);
            transition: all 0.3s;
            box-shadow: 0 3px 5px rgba(0, 0, 0, 0.1);
        }

        .control-btn:hover {
            background-color: var(--pastel-lavender);
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.15);
        }

        .indicator {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 15px;
        }

        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #ccc;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .dot.active {
            background-color: var(--pastel-lavender);
        }
    </style>
</head>

<body>
    <h1>Pastel Image Gallery</h1>

    <div class="gallery-container">
        <!-- Slideshow -->
        <div class="slideshow">
            <div class="slide active">
                <img src="nature.jpeg" alt="Nature">
                <div class="slide-caption">Beautiful Nature</div>
            </div>
            <div class="slide">
                <img src="nature.jpeg" alt="Ocean">
                <div class="slide-caption">Calm Ocean</div>
            </div>
            <div class="slide">
                <img src="nature.jpeg" alt="Mountain">
                <div class="slide-caption">Majestic Mountains</div>
            </div>
            <div class="slide">
                <img src="nature.jpeg" alt="Flowers">
                <div class="slide-caption">Colorful Flowers</div>
            </div>
            <div class="slide">
                <img src="nature.jpeg" alt="Sunset">
                <div class="slide-caption">Stunning Sunset</div>
            </div>
        </div>

        <!-- Indicator dots -->
        <div class="indicator">
            <div class="dot active" data-index="0"></div>
            <div class="dot" data-index="1"></div>
            <div class="dot" data-index="2"></div>
            <div class="dot" data-index="3"></div>
            <div class="dot" data-index="4"></div>
        </div>

        <!-- Controls -->
        <div class="controls">
            <button class="control-btn" id="prev-btn">Previous</button>
            <button class="control-btn" id="next-btn">Next</button>
            <button class="control-btn" id="pause-btn">Pause</button>
        </div>

        <!-- Thumbnail Gallery -->
        <div class="thumbnail-gallery">
            <img src="nature.jpeg" alt="Nature" class="thumbnail">
            <img src="nature.jpeg" alt="Ocean" class="thumbnail">
            <img src="nature.jpeg" alt="Mountain" class="thumbnail">
            <img src="nature.jpeg" alt="Flowers" class="thumbnail">
            <img src="nature.jpeg" alt="Sunset" class="thumbnail">
        </div>
    </div>

    <!-- Modal for enlarged image -->
    <div class="modal" id="image-modal">
        <span class="close">&times;</span>
        <img class="modal-content" id="modal-image">
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            // Slideshow functionality
            const slides = document.querySelectorAll('.slide');
            const dots = document.querySelectorAll('.dot');
            const prevBtn = document.getElementById('prev-btn');
            const nextBtn = document.getElementById('next-btn');
            const pauseBtn = document.getElementById('pause-btn');
            let currentSlide = 0;
            let slideInterval;

            // Initialize slideshow
            function startSlideshow() {
                slideInterval = setInterval(nextSlide, 3000);
            }

            // Go to specific slide
            function goToSlide(n) {
                slides[currentSlide].classList.remove('active');
                dots[currentSlide].classList.remove('active');
                currentSlide = (n + slides.length) % slides.length;
                slides[currentSlide].classList.add('active');
                dots[currentSlide].classList.add('active');
            }

            // Next slide
            function nextSlide() {
                goToSlide(currentSlide + 1);
            }

            // Previous slide
            function prevSlide() {
                goToSlide(currentSlide - 1);
            }

            // Pause slideshow
            function pauseSlideshow() {
                clearInterval(slideInterval);
                pauseBtn.textContent = 'Play';
                pauseBtn.onclick = playSlideshow;
            }

            // Play slideshow
            function playSlideshow() {
                startSlideshow();
                pauseBtn.textContent = 'Pause';
                pauseBtn.onclick = pauseSlideshow;
            }

            // Event listeners
            nextBtn.addEventListener('click', nextSlide);
            prevBtn.addEventListener('click', prevSlide);
            pauseBtn.addEventListener('click', pauseSlideshow);

            // Dot indicators
            dots.forEach(dot => {
                dot.addEventListener('click', function () {
                    const slideIndex = parseInt(this.getAttribute('data-index'));
                    goToSlide(slideIndex);
                });
            });

            // Start the slideshow
            startSlideshow();

            // Thumbnail gallery functionality
            const thumbnails = document.querySelectorAll('.thumbnail');
            const modal = document.getElementById('image-modal');
            const modalImg = document.getElementById('modal-image');
            const closeBtn = document.querySelector('.close');

            // Open modal with clicked thumbnail
            thumbnails.forEach((thumbnail, index) => {
                thumbnail.addEventListener('click', function () {
                    modal.style.display = 'block';
                    modalImg.src = this.src;

                    // Also update the slideshow to match the clicked thumbnail
                    goToSlide(index);
                    pauseSlideshow();
                });
            });

            // Close modal
            closeBtn.addEventListener('click', function () {
                modal.style.display = 'none';
            });

            // Close modal when clicking outside the image
            window.addEventListener('click', function (event) {
                if (event.target === modal) {
                    modal.style.display = 'none';
                }
            });

            // Keyboard navigation
            document.addEventListener('keydown', function (e) {
                if (modal.style.display === 'block') {
                    if (e.key === 'Escape') {
                        modal.style.display = 'none';
                    }
                } else {
                    if (e.key === 'ArrowRight') {
                        nextSlide();
                    } else if (e.key === 'ArrowLeft') {
                        prevSlide();
                    } else if (e.key === ' ') {
                        if (pauseBtn.textContent === 'Pause') {
                            pauseSlideshow();
                        } else {
                            playSlideshow();
                        }
                    }
                }
            });
        });
    </script>
</body>

</html>
