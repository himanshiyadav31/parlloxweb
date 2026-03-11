<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Parallax Website</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }body {
  line-height: 1.6;
}

.parallax {
  height: 100vh;
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
}

.parallax-1 {
  background-image: url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee');
}

.parallax-2 {
  background-image: url('https://images.unsplash.com/photo-1501785888041-af3ef285b470');
}

.content {
  padding: 60px 80px;
  background: #f4f4f4;
  color: #333;
}

h1 {
  font-size: 3rem;
  background: rgba(0,0,0,0.5);
  padding: 20px 40px;
  border-radius: 10px;
}

h2 {
  margin-bottom: 20px;
}

@media (max-width: 768px) {
  .parallax {
    background-attachment: scroll; /* mobile fix */
  }

  .content {
    padding: 40px 20px;
  }

  h1 {
    font-size: 2rem;
  }
}

  </style>
</head>
<body>  <div class="parallax parallax-1">
    <h1>Welcome to My Parallax Site</h1>
  </div>  <div class="content">
    <h2>About Section</h2>
    <p>
      This is a simple parallax scrolling website using only HTML and CSS.
      The background images stay fixed while the content scrolls.
      This effect is commonly used in modern landing pages.
    </p>
  </div>  <div class="parallax parallax-2">
    <h1>Scroll Effect</h1>
  </div>  <div class="content">
    <h2>More Content</h2>
    <p>
      You can add more sections like services, portfolio, or contact.
      Replace the image URLs with your own images for better results.
    </p>
  </div></body>
</html> 
