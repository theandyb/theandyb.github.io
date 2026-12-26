<nav class="navbar">
    <div class="brand">Andy Beck</div>
    <ul class="nav-links">
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/projects">Projects</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>

<style>
  .navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background-color: #1e293b;
    color: white;
  }

  .brand {
    font-size: 1.25rem;
    font-weight: bold;
  }

  .nav-links {
    list-style: none;
    display: flex;
    gap: 1.5rem;
    margin: 0;
    padding: 0;
  }

  .nav-links a {
    color: #e2e8f0;
    text-decoration: none;
    font-weight: 500;
  }

  .nav-links a:hover {
    color: #38bdf8;
  }
</style>