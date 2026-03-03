<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>iPlay Box - Dashboard</title>
<script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 font-sans flex min-h-screen">

  <!-- Sidebar -->
  <aside class="w-64 bg-gray-900 text-white flex flex-col p-6">
    <h1 class="text-2xl font-bold text-purple-500 mb-10">iPlay Box</h1>
    <nav class="flex flex-col space-y-4 text-gray-300">
      <a href="#" class="hover:text-white">Dashboard</a>
      <a href="#" class="hover:text-white">My Music</a>
      <a href="#" class="hover:text-white">Upload</a>
      <a href="#" class="hover:text-white">Royalties</a>
      <a href="#" class="hover:text-white">Settings</a>
    </nav>
  </aside>

  <!-- Main Content -->
  <div class="flex-1 flex flex-col">

    <!-- Topbar -->
    <header class="bg-gray-900 text-white p-4 flex justify-between items-center border-b border-gray-800">
      <h2 class="text-lg font-semibold">Dashboard</h2>
      <button class="bg-purple-600 hover:bg-purple-700 px-4 py-2 rounded-lg font-semibold transition">
        + Upload Music
      </button>
    </header>

    <!-- Main Dashboard -->
    <main class="p-6 overflow-y-auto flex-1">

      <!-- Upload Panel -->
      <div class="bg-white rounded-2xl shadow-lg p-8 mb-10">
        <h3 class="text-2xl font-bold mb-6">Upload Your Track</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label class="block text-sm font-medium mb-1">Track Title</label>
            <input type="text" placeholder="Song Name" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Artist Name</label>
            <input type="text" placeholder="Artist" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">ISRC</label>
            <input type="text" placeholder="SAIPL2600001" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Cover Art</label>
            <input type="file" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500">
          </div>
        </div>

        <!-- Platforms Icons -->
        <div class="mt-6 flex items-center space-x-4">
          <img src="https://upload.wikimedia.org/wikipedia/commons/1/19/Spotify_logo_without_text.svg" alt="Spotify" class="h-8">
          <img src="https://upload.wikimedia.org/wikipedia/commons/d/d5/Apple_Music_logo.svg" alt="Apple Music" class="h-8">
          <img src="https://upload.wikimedia.org/wikipedia/commons/9/9f/TikTok_logo.svg" alt="TikTok" class="h-8">
          <img src="https://upload.wikimedia.org/wikipedia/commons/4/4f/YouTube_Music_logo.svg" alt="YouTube Music" class="h-8">
        </div>

        <div class="mt-6 flex justify-end">
          <button class="bg-purple-600 hover:bg-purple-700 px-6 py-2 rounded-lg font-semibold transition">Upload Track</button>
        </div>
      </div>

      <!-- Stats Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-white">
          <p class="text-gray-400 text-sm">Total Releases</p>
          <h3 class="text-2xl font-bold mt-2">12</h3>
        </div>
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-white">
          <p class="text-gray-400 text-sm">Total Streams</p>
          <h3 class="text-2xl font-bold mt-2">145,320</h3>
        </div>
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-white">
          <p class="text-gray-400 text-sm">Available Balance</p>
          <h3 class="text-2xl font-bold mt-2">$1,240</h3>
        </div>
      </div>

      <!-- Recent Releases Table -->
      <div class="bg-white rounded-2xl shadow-lg p-6">
        <h3 class="text-xl font-bold mb-4">Recent Releases</h3>
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-gray-100">
              <th class="p-3 border-b">Title</th>
              <th class="p-3 border-b">ISRC</th>
              <th class="p-3 border-b">Artist</th>
              <th class="p-3 border-b">Status</th>
            </tr>
          </thead>
          <tbody>
            <tr class="hover:bg-gray-50">
              <td class="p-3 border-b">My Song 1</td>
              <td class="p-3 border-b">SAIPL2600001</td>
              <td class="p-3 border-b">iPlay</td>
              <td class="p-3 border-b text-green-600 font-semibold">Uploaded</td>
            </tr>
            <tr class="hover:bg-gray-50">
              <td class="p-3 border-b">My Song 2</td>
              <td class="p-3 border-b">SAIPL2600002</td>
              <td class="p-3 border-b">iPlay</td>
              <td class="p-3 border-b text-yellow-600 font-semibold">Processing</td>
            </tr>
          </tbody>
        </table>
      </div>

    </main>

  </div>

</body>
</html>
