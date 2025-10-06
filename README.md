# Parimal
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GrabNGo Parimal - Reseller</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family:'Segoe UI', sans-serif; background:#f4f7f8; color:#333; scroll-behavior:smooth; }
  a { text-decoration:none; color:inherit; }

  header { background: linear-gradient(90deg,#0d6efd,#6610f2); color:white; padding:30px 20px; text-align:center; position:sticky; top:0; z-index:1000; }
  header h1 { font-size:2.5em; margin-bottom:10px; }
  nav a { margin:0 15px; font-weight:600; transition:0.3s; }
  nav a:hover { color:#ffc107; }

  #hero { padding:100px 20px; text-align:center; background: url('https://images.unsplash.com/photo-1522202176988-66273c2fd55f') no-repeat center/cover; color:white; }
  #hero h2 { font-size:2.5em; margin-bottom:20px; text-shadow:2px 2px 8px rgba(0,0,0,0.5); }
  #hero p { font-size:1.2em; margin-bottom:30px; text-shadow:1px 1px 5px rgba(0,0,0,0.5); }
  #hero a { padding:10px 25px; background:#ffc107; color:#333; font-weight:bold; border-radius:50px; transition:0.3s; }
  #hero a:hover { background:#e0a800; }

  section { padding:80px 20px; max-width:1000px; margin:auto; }
  section h2 { font-size:2em; color:#0d6efd; margin-bottom:30px; text-align:center; }
  section p { text-align:center; font-size:1.1em; max-width:700px; margin:0 auto 20px auto; }

  .projects { display:flex; flex-wrap:wrap; justify-content:center; gap:25px; }
  .project { background:white; padding:25px; flex:1 1 280px; box-shadow:0 4px 15px rgba(0,0,0,0.1); border-radius:15px; transition:transform 0.3s, box-shadow 0.3s; }
  .project:hover { transform:translateY(-10px); box-shadow:0 8px 25px rgba(0,0,0,0.15); }
  .project h3 { margin-bottom:15px; color:#6610f2; }

  #contact a { color:#0d6efd; font-weight:bold; transition:0.3s; }
  #contact a:hover { color:#6610f2; }

  footer { background:#333; color:white; text-align:center; padding:25px; font-size:0.9em; }

  .fade-in { opacity:0; transform:translateY(20px); animation: fadeInUp 1s forwards; }
  .fade-in-delay { animation-delay:0.3s; }
  .fade-in-delay2 { animation-delay:0.6s; }
  @keyframes fadeInUp { to { opacity:1; transform:translateY(0); } }
</style>
</head>
<body>

<header>
  <h1>GrabNGo Parimal</h1>
  <nav>
    <a href="#about">About Me</a>
    <a href="#projects">Services</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section id="hero">
  <h2 class="fade-in">Hi, I'm GrabNGo Parimal</h2>
  <p class="fade-in-delay">Reseller based in Hyderabad Darussalam, providing top-quality services and products.</p>
  <a href="#projects" class="fade-in-delay2">See My Services</a>
</section>

<section id="about">
  <h2 class="fade-in">About Me</h2>
  <p class="fade-in-delay">I am a dedicated reseller helping clients find the best products with reliable service. My focus is on quality, trust, and customer satisfaction.</p>
</section>

<section id="projects">
  <h2 class="fade-in">Services</h2>
  <div class="projects">
    <div class="project fade-in">
      <h3>Product Reselling</h3>
      <p>High-quality products sourced and delivered to your doorstep with excellent service.</p>
    </div>
    <div class="project fade-in fade-in-delay">
      <h3>Customer Support</h3>
      <p>Reliable communication and assistance for all purchases, ensuring satisfaction.</p>
    </div>
    <div class="project fade-in fade-in-delay2">
      <h3>Special Offers</h3>
      <p>Exclusive deals and promotions available to loyal customers and new clients alike.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2 class="fade-in">Contact Me</h2>
  <p class="fade-in-delay">Email: <a href="mailto:thakurparimal301@gmail.com">thakurparimal301@gmail.com</a></p>
  <p class="fade-in-delay2">Facebook: <a href="https://www.facebook.com/thakur.parimal.54" target="_blank">facebook.com/thakur.parimal.54</a></p>
</section>

<footer>
  &copy; 2025 GrabNGo Parimal. All rights reserved.
</footer>

</body>
</html>
