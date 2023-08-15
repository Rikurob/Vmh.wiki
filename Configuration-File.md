<form id="jsonCreatorForm">
  <label for="entityType">Entity Type:</label>
  <input type="text" id="entityType" name="entityType" required>
  <label for="min">Min:</label>
  <input type="number" id="min" name="min" required>
  <label for="max">Max:</label>
  <input type="number" id="max" name="max" required>
  <!-- Add other fields as necessary -->
  <input type="submit" value="Create JSON">
</form>

<pre id="jsonOutput"></pre>