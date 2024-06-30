<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ly.JS Installation Test</title>
  <script src="https://cdn.jsdelivr.net/gh/Lychan23/Ly.JS/"></script>
</head>
<body>
  <h1>Ly.JS Installation Test</h1>
  <script>
    if (typeof Ly !== 'undefined') {
      console.log('Ly.JS is successfully loaded!');
    } else {
      console.error('Failed to load Ly.JS.');
    }
  </script>
</body>
</html>
