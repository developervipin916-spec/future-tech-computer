<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Future Tech Computer Institute</title>

  <!-- Tailwind -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700&display=swap" rel="stylesheet">

  <style>
    body { font-family: Inter, sans-serif; }
    .hero-bg { background: linear-gradient(to right, #667eea, #764ba2); }
    .logo { font-family: 'Montserrat', sans-serif; }
    .modal { display:none; position:fixed; inset:0; background:rgba(0,0,0,.6); z-index:50;}
    .modal-content { background:#fff; max-width:500px; margin:10% auto; padding:20px; border-radius:12px;}
  </style>
</head>

<body class="bg-gray-50">

<!-- ================= HEADER ================= -->
<header class="hero-bg text-white sticky top-0 z-40">
  <div class="max-w-7xl mx-auto px-4 py-3 flex justify-between items-center">

    <div class="flex items-center gap-3">
      <img src="logo.png" class="w-14 h-14 rounded-full">
      <div class="logo">
        <div class="text-xl font-bold">FUTURE TECH</div>
        <div class="text-yellow-300 text-sm">Computer Institute</div>
      </div>
    </div>

    <!-- Desktop Menu -->
    <nav class="hidden md:flex gap-6">
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#courses">Courses</a>
      <a href="#contact">Contact</a>
    </nav>

    <!-- Mobile Button -->
    <button id="menuBtn" class="md:hidden text-3xl">☰</button>
  </div>

  <!-- Mobile Menu -->
  <div id="mobileMenu" class="hidden md:hidden bg-indigo-700 text-center py-4 space-y-3">
    <a href="#home" class="block">Home</a>
    <a href="#about" class="block">About</a>
    <a href="#courses" class="block">Courses</a>
    <a href="#contact" class="block">Contact</a>
  </div>
</header>

<!-- ================= HERO ================= -->
<section id="home" class="relative h-screen text-white flex items-center justify-center">
  <video autoplay muted loop playsinline preload="none"
    class="absolute inset-0 w-full h-full object-cover">
    <source src="https://www.w3schools.com/html/movie.mp4" type="video/mp4">
  </video>
  <div class="absolute inset-0 bg-black/50"></div>

  <div class="relative text-center px-4">
    <h1 class="text-4xl md:text-5xl font-bold mb-4">Unlock Your Digital Future</h1>
    <p class="max-w-xl mx-auto mb-6">
      Learn Computer Courses & Digital Skills with Practical Training
    </p>
    <button id="enrollBtn"
      class="bg-yellow-400 text-black px-8 py-3 rounded-full font-bold">
      Enroll Now
    </button>
  </div>
</section>

<!-- ================= ABOUT ================= -->
<section id="about" class="py-16 bg-white">
  <div class="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-8">
    <img src="https://via.placeholder.com/500" class="rounded-lg shadow">
    <div>
      <h2 class="text-3xl font-bold mb-4">About Us</h2>
      <p class="text-gray-600">
        Future Tech Computer Institute provides practical computer education
        with job-ready skills. Our focus is hands-on learning for real careers.
      </p>
    </div>
  </div>
</section>

<!-- ================= COURSES ================= -->
<section id="courses" class="py-16 bg-gray-100">
  <div class="max-w-6xl mx-auto px-4">
    <h2 class="text-3xl font-bold text-center mb-10">Our Courses</h2>

    <div class="grid md:grid-cols-3 gap-6">
      <div class="bg-white p-6 rounded shadow">
        <h3 class="font-bold text-xl">ADCA</h3>
        <p class="text-gray-600 mt-2">Advanced Diploma in Computer Applications</p>
      </div>
      <div class="bg-white p-6 rounded shadow">
        <h3 class="font-bold text-xl">CCC</h3>
        <p class="text-gray-600 mt-2">Course on Computer Concepts</p>
      </div>
      <div class="bg-white p-6 rounded shadow">
        <h3 class="font-bold text-xl">DCA</h3>
        <p class="text-gray-600 mt-2">Diploma in Computer Applications</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<section id="contact" class="py-16 bg-white">
  <div class="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-8">
    <div>
      <h2 class="text-3xl font-bold mb-4">Contact Us</h2>
      <p><strong>Phone:</strong> 9794477916</p>
      <p><strong>Email:</strong> vipinprajapati8012@gmail.com</p>
    </div>

    <!-- Contact Form -->
    <form action="https://formspree.io/f/xrekykog" method="POST"
      class="bg-gray-100 p-6 rounded shadow space-y-4">
      <input type="text" name="Name" placeholder="Your Name" required class="w-full p-3 rounded">
      <input type="email" name="Email" placeholder="Your Email" required class="w-full p-3 rounded">
      <textarea name="Message" placeholder="Message" class="w-full p-3 rounded"></textarea>
      <button class="bg-blue-600 text-white px-6 py-3 rounded w-full">
        Send Message
      </button>
    </form>
  </div>
</section>

<!-- ================= REGISTRATION MODAL ================= -->
<div id="modal" class="modal">
  <div class="modal-content">
    <h2 class="text-2xl font-bold mb-4">Course Registration</h2>

    <!-- Registration Form -->
    <form action="https://formspree.io/f/xrekykog" method="POST" class="space-y-3">
      <input name="Full Name" required placeholder="Full Name" class="w-full p-3 border rounded">
      <input name="Email" type="email" required placeholder="Email" class="w-full p-3 border rounded">
      <input name="Phone" required placeholder="Phone" class="w-full p-3 border rounded">
      <select name="Course" class="w-full p-3 border rounded">
        <option>ADCA</option>
        <option>CCC</option>
        <option>DCA</option>
      </select>
      <button class="bg-green-600 text-white w-full py-3 rounded">
        Submit Registration
      </button>
    </form>

    <button id="closeModal" class="mt-4 text-red-600 w-full">Close</button>
  </div>
</div>

<!-- ================= FOOTER ================= -->
<footer class="bg-gray-800 text-white text-center py-6">
  © 2026 Future Tech Computer Institute
</footer>

<!-- ================= JS ================= -->
<script>
  // Mobile Menu
  document.getElementById("menuBtn").onclick = () =>
    document.getElementById("mobileMenu").classList.toggle("hidden");

  // Modal
  const modal = document.getElementById("modal");
  document.getElementById("enrollBtn").onclick = () => modal.style.display = "block";
  document.getElementById("closeModal").onclick = () => modal.style.display = "none";
  window.onclick = e => { if(e.target === modal) modal.style.display="none"; };
</script>

</body>
</html>
