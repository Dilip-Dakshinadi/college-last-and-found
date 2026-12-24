<!DOCTYPE html>
<html>
<head>
<title>Lost and Found</title>
<style>
  body { font-family: sans-serif; margin: 20px; }
  .form-group { margin-bottom: 10px; }
  input, button { padding: 8px; }
  ul { list-style-type: none; padding: 0; }
  li { border: 1px solid #ccc; padding: 10px; margin-bottom: 5px; display: flex; justify-content: space-between; }
</style>
</head>
<body>

<h2>Campus Lost & Found</h2>

<div class="form-group">
  <input type="text" id="itemName" placeholder="Item Name">
  <input type="text" id="itemLocation" placeholder="Location Found">
  <button onclick="addItem()">Add Item</button>
</div>

<input type="text" id="searchBox" placeholder="Search items..." onkeyup="searchItems()">

<ul id="itemList">
  <!-- Items appear here -->
</ul>

<script>
function addItem() {
  const name = document.getElementById('itemName').value;
  const loc = document.getElementById('itemLocation').value;
  if(!name || !loc) return;
  
  const li = document.createElement('li');
  li.innerHTML = `<span><strong>${name}</strong> (Found near: ${loc})</span> <button onclick="this.parentElement.remove()">Returned</button>`;
  document.getElementById('itemList').appendChild(li);
  
  document.getElementById('itemName').value = '';
  document.getElementById('itemLocation').value = '';
}

function searchItems() {
  const filter = document.getElementById('searchBox').value.toUpperCase();
  const li = document.getElementById('itemList').getElementsByTagName('li');
  for (let i = 0; i < li.length; i++) {
    const text = li[i].textContent;
    li[i].style.display = text.toUpperCase().indexOf(filter) > -1 ? "" : "none";
  }
}
</script>

</body>
</html>
