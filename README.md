<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Pi Market Conakry</title>
  <script src="https://sdk.minepi.com/pi-sdk.js"></script>

  <style>
    body {
      font-family: Arial;
      margin: 0;
      background: #f5f5f5;
    }
    header {
      background: #6c2bd9;
      color: white;
      padding: 20px;
      text-align: center;
    }
    .container {
      padding: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }
    .card {
      background: white;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      overflow: hidden;
      text-align: center;
      padding-bottom: 15px;
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }
    .price {
      color: #6c2bd9;
      font-weight: bold;
    }
    button {
      background: #6c2bd9;
      color: white;
      border: none;
      padding: 10px;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>

<body>

<header>
  <h1>🛒 Pi Market Conakry</h1>
  <p>Paiement en Pi disponible</p>
</header>

<div class="container">

  <div class="card">
    <img src="https://images.unsplash.com/photo-1585386959984-a41552231658">
    <h3>Parfum</h3>
    <p class="price">5 Pi</p>
    <button onclick="payer(5,'Parfum')">Payer avec Pi</button>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1523381210434-271e8be1f52b">
    <h3>T-shirt</h3>
    <p class="price">3 Pi</p>
    <button onclick="payer(3,'T-shirt')">Payer avec Pi</button>
  </div>

</div>

<script>
const Pi = window.Pi;
Pi.init({ version: "2.0" });

function payer(montant, produit) {
  Pi.createPayment({
    amount: montant,
    memo: "Achat " + produit,
    metadata: { produit: produit }
  }, {
    onReadyForServerApproval: function(paymentId) {},
    onReadyForServerCompletion: function(paymentId, txid) {
      alert("Paiement réussi !");
    },
    onCancel: function(paymentId) {
      alert("Paiement annulé");
    },
    onError: function(error) {
      console.error(error);
    }
  });
}
</script>

</body>
</html>
