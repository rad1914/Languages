Flujo capsulas IA/TikTok (kiosk Chrome :0 logged-in, perfil /tmp/chrome-profile-persistent, CDP 9222): toolkit en /root/Documents/scripts/tiktok-flow/ (gemini-capsule.js para generar+descargar cápsula, tiktok-upload-schedule.js para subir y agendar con visibilidad Friends —privadas no se pueden agendar—, tiktok-verify.js para revisar Posts; README.md con detalles). Copiar videos a /root/Documents/gemini-video/. gofile: curl -F "file=@<path>" https://upload.gofile.io/uploadFile
§
User wants new video generation with schedules at 9:00, 15:30, 19:30, no repeated ideas, fill gaps with new generation
§
Gemini/TikTok capsule pipeline: toolkit at /root/Documents/scripts/tiktok-flow/ — gemini-capsule.js (generate + download capsule), tiktok-upload-schedule.js (upload & schedule; Friends visibility only, private videos can't be scheduled), tiktok-verify.js (review Posts); README.md has details. Copy finished videos to /root/Documents/gemini-video/. gofile upload: curl -F "file=@<path>" https://upload.gofile.io/uploadFile. Kiosk Chrome on :0 logged in, profile /tmp/chrome-profile-persistent, CDP port 9222. Desired schedule: videos at 9:00, 15:30, 19:30, no repeated ideas, fill gaps with new generation.
§
Updated schedule times for Gemini/TikTok capsule pipeline: videos to post at 9:30, 15:33, 19:30 (replaces earlier 9:00, 15:30, 19:30). No repeated ideas; fill gaps with new generation. Toolkit unchanged: /root/Documents/scripts/tiktok-flow/ (gemini-capsule.js, tiktok-upload-schedule.js, tiktok-verify.js, README.md). Videos copied to /root/Documents/gemini-video/. Kiosk Chrome CDP 127.0.0.1:9222, DISPLAY=:0, profile /tmp/chrome-profile-persistent. TikTok visibility Friends only (private can't be scheduled). gofile upload available as fallback.
§
Arch congelado como baseline: no más limpieza agresiva; no tocar Mesa/Vulkan/LLVM/Node.js/PM2/AMD ni drivers.
§
Regla: nunca instalar paquetes en la máquina host; usar siempre distrobox y apagarlo (turn off) al terminar.
§
Regla: delegar todo el trabajo a subagente dedicado; nunca trabajar manualmente en la sesión principal.
