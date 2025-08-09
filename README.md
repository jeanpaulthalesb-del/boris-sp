<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Boris Shop - Boutique & Services Marketing Digital</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
  * {
    box-sizing: border-box;
  }
  body {
    margin: 0; 
    font-family: 'Roboto', sans-serif;
    background: #e6f0ff;
    color: #003366;
  }
  header {
    background: linear-gradient(90deg, #0052cc, #3399ff);
    padding: 20px 40px;
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  header h1 {
    margin: 0;
    font-weight: 900;
    letter-spacing: 4px;
    font-size: 2.8rem;
    color: #ffcc00;
    text-shadow:
       0 0 5px #fff,
       0 0 10px #ffcc00,
       0 0 20px #ffcc00,
       0 0 30px #ffcc00,
       0 0 40px #ffcc00,
       0 0 50px #ffcc00,
       0 0 60px #ffcc00;
    animation: glow 2s ease-in-out infinite alternate;
  }
  @keyframes glow {
    from {
      text-shadow:
       0 0 5px #fff,
       0 0 10px #ffcc00,
       0 0 20px #ffcc00,
       0 0 30px #ffcc00,
       0 0 40px #ffcc00,
       0 0 50px #ffcc00,
       0 0 60px #ffcc00;
    }
    to {
      text-shadow:
       0 0 10px #fff,
       0 0 15px #ffdb4d,
       0 0 25px #ffdb4d,
       0 0 35px #ffdb4d,
       0 0 45px #ffdb4d,
       0 0 55px #ffdb4d,
       0 0 65px #ffdb4d;
    }
  }
  nav button {
    background-color: #004080;
    border: none;
    padding: 10px 18px;
    color: white;
    cursor: pointer;
    font-size: 14px;
    border-radius: 5px;
    transition: background-color 0.3s;
  }
  nav button:hover {
    background-color: #003366;
  }
  main {
    padding: 20px 40px;
  }
  .marketing {
    background: #cce0ff;
    padding: 25px;
    margin-bottom: 30px;
    border-radius: 8px;
    box-shadow: 0 0 15px #99c2ff66;
  }
  .marketing h2 {
    margin-top: 0;
    color: #003366;
  }
  .contact-services {
    background: #fff5cc;
    padding: 25px;
    margin-bottom: 30px;
    border-radius: 8px;
    box-shadow: 0 0 15px #ffdb4d88;
  }
  .contact-services h2 {
    margin-top: 0;
    color: #996600;
  }
  .contact-services p {
    font-size: 1rem;
  }
  .contact-services form {
    margin-top: 15px;
  }
  .contact-services label {
    display: block;
    margin: 10px 0 5px;
    font-weight: 600;
  }
  .contact-services input, 
  .contact-services textarea {
    width: 100%;
    padding: 8px;
    border: 1px solid #ccaa33;
    border-radius: 4px;
    font-size: 1rem;
  }
  .contact-services textarea {
    resize: vertical;
    min-height: 80px;
  }
  .contact-services button {
    margin-top: 12px;
    background-color: #cc9900;
    color: #fff;
    border: none;
    padding: 10px 18px;
    font-weight: 700;
    cursor: pointer;
    border-radius: 5px;
    transition: background-color 0.3s;
  }
  .contact-services button:hover {
    background-color: #996600;
  }
  .products {
    display: grid;
    grid-template-columns: repeat(auto-fill,minmax(180px,1fr));
    gap: 15px;
  }
  .product-card {
    background: white;
    border-radius: 8px;
    box-shadow: 0 0 7px #b3d1ff;
    padding: 15px;
    display: flex;
    flex-direction: column;
    align-items: center;
    transition: transform 0.2s ease;
  }
  .product-card:hover {
    transform: scale(1.05);
    box-shadow: 0 0 15px #3399ffaa;
  }
  .product-card img {
    width: 130px;
    height: 130px;
    object-fit: contain;
    margin-bottom: 10px;
    border-radius: 5px;
    box-shadow: 0 0 8px #a3bfff;
  }
  .product-name {
    font-weight: 700;
    font-size: 14px;
    margin-bottom: 8px;
    text-align: center;
    min-height: 50px;
  }
  .product-price {
    color: #0066cc;
    font-weight: 700;
    margin-bottom: 10px;
  }
  .btn-add {
    background-color: #3399ff;
    color: white;
    border: none;
    padding: 8px 12px;
    cursor: pointer;
    border-radius: 5px;
    font-weight: 600;
    transition: background-color 0.3s;
  }
  .btn-add:hover {
    background-color: #0052cc;
  }
  aside {
    position: fixed;
    top: 80px;
    right: 20px;
    width: 350px;
    max-height: 90vh;
    background: white;
    border-radius: 8px;
    box-shadow: 0 0 12px #3399ffaa;
    padding: 20px;
    overflow-y: auto;
    font-size: 14px;
    z-index: 200;
  }
  aside h2 {
    margin-top: 0;
    color: #003366;
    font-weight: 900;
    margin-bottom: 10px;
  }
  .cart-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    border-bottom: 1px solid #ddd;
    padding-bottom: 8px;
    gap: 8px;
  }
  .cart-item-name {
    flex: 1;
  }
  .cart-item-qty-controls {
    display: flex;
    align-items: center;
    gap: 5px;
  }
  .cart-item-qty-controls button {
    font-weight: 700;
    padding: 2px 6px;
    cursor: pointer;
    border-radius: 3px;
    border: 1px solid #3399ff;
    background: #e6f0ff;
    color: #004080;
    user-select: none;
  }
  .cart-item-qty-controls button:hover {
    background: #3399ff;
    color: white;
  }
  .cart-item-qty {
    min-width: 24px;
    text-align: center;
    font-weight: 700;
  }
  .cart-item-price {
    width: 70px;
    text-align: right;
    font-weight: 700;
    color: #004080;
  }
  .btn-remove {
    background: transparent;
    border: none;
    color: #cc0000;
    cursor: pointer;
    font-weight: 700;
    font-size: 18px;
    user-select: none;
  }
  .cart-total {
    border-top: 2px solid #3399ff;
    margin-top: 15px;
    padding-top: 10px;
    font-weight: 900;
    font-size: 18px;
    color: #0052cc;
    text-align: right;
  }
  form.order-form {
    margin-top: 15px;
  }
  form.order-form label {
    display: block;
    margin: 8px 0 4px;
    font-weight: 600;
  }
  form.order-form input, 
  form.order-form select {
    width: 100%;
    padding: 7px;
    border-radius: 4px;
    border: 1px solid #3399ff;
    font-size: 14px;
  }
  form.order-form button {
    margin-top: 12px;
    width: 100%;
    padding: 10px;
    font-weight: 700;
    background-color: #3399ff;
    border: none;
    border-radius: 5px;
    color: white;
    cursor: pointer;
    transition: background-color 0.3s;
  }
  form.order-form button:hover {
    background-color: #0052cc;
  }
  @media(max-width: 900px){
    aside {
      position: static;
      width: 100%;
      max-height: none;
      margin-top: 20px;
    }
    main {
      padding: 20px;
    }
  }
</style>
</head>
<body>

<header>
  <h1>Boris Shop</h1>
  <nav>
    <button onclick="toggleCart()">🛒 Voir Panier (<span id="cart-count">0</span>)</button>
  </nav>
</header>

<main>
  <section class="marketing">
    <h2>Marketing & Communication Digital</h2>
    <p>Bienvenue chez Boris Shop, votre boutique en ligne dédiée aux produits marketing, communication digitale et plus encore.</p>
    <p>Faites la publicité de votre domaine avec style et simplicité grâce à notre boutique moderne, rapide et facile à utiliser.</p>
    <p>Nous proposons également une gamme étendue d'articles dans les domaines suivants :</p>
    <ul>
      <li>Informatique (ordinateurs portables, souris sans fil, claviers mécaniques, casques audio, imprimantes laser)</li>
      <li>Matériel professionnel (projecteurs, sacs pour ordinateur, disques durs externes, routeurs Wi-Fi, clés USB)</li>
      <li>Librairie (cahiers A4, stylos bille, bloc-notes, livres de marketing, agrafeuses)</li>
    </ul>
  </section>

  <section class="products" id="products"></section>

  <section class="contact-services">
    <h2>Contactez-nous pour des services d'animation et marketing</h2>
    <p>Vous souhaitez bénéficier de nos services professionnels en marketing digital, animation graphique, création de contenu ou communication ? Remplissez le formulaire ci-dessous, nous vous répondrons rapidement.</p>
    <form id="contactForm">
      <label for="contactName">Nom complet</label>
      <input type="text" id="contactName" name="contactName" required />

      <label for="contactEmail">Email</label>
      <input type="email" id="contactEmail" name="contactEmail" required />

      <label for="contactMessage">Votre demande</label>
      <textarea id="contactMessage" name="contactMessage" required></textarea>

      <button type="submit">Envoyer la demande</button>
    </form>
    <div id="contactResponse" style="margin-top:12px;color:green; font-weight:700;"></div>
  </section>
</main>

<aside id="cart" style="display:none;">
  <h2>Votre Panier</h2>
  <div id="cart-items"></div>
  <div class="cart-total" id="cart-total">Total : 0 FCFA</div>
  <form class="order-form" id="orderForm">
    <h3>Passer la commande</h3>
    <label for="firstName">Prénom</label>
    <input type="text" id="firstName" name="firstName" required />
    <label for="lastName">Nom</label>
    <input type="text" id="lastName" name="lastName" required />
    <label for="email">Email</label>
    <input type="email" id="email" name="email" required />
    <label for="ville">Ville / Région</label>
    <select id="ville" name="ville" required>
      <option value="">-- Choisissez une région --</option>
      <option value="Niamey">Niamey</option>
      <option value="Agadez">Agadez</option>
      <option value="Diffa">Diffa</option>
      <option value="Dosso">Dosso</option>
      <option value="Tahoua">Tahoua</option>
      <option value="Maradi">Maradi</option>
    </select>
    <label for="payment">Mode de paiement</label>
    <select id="payment" name="payment" required>
      <option value="">-- Choisissez un mode --</option>
      <option value="My Nita">My Nita</option>
      <option value="Amana">Amana</option>
      <option value="Niya">Niya</option>
      <option value="Alizza">Alizza</option>
    </select>
    <button type="submit">Lancer la commande</button>
  </form>
  <div id="orderResponse" style="margin-top:12px; font-weight:700;"></div>
</aside>

<script>
  // Produits par catégories avec noms & images adaptés
  const productTemplates = {
    "Informatique": [
      {name:"Souris sans fil Logitech M330", price:25000, image:"https://images.unsplash.com/photo-1587825140708-c35f6d1ee1a0?auto=format&fit=crop&w=400&q=80"},
      {name:"Clavier mécanique Corsair K70", price:120000, image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=400&q=80"},
      {name:"Casque audio Bose QC35", price:90000, image:"https://images.unsplash.com/photo-1511367461989-f85a21fda167?auto=format&fit=crop&w=400&q=80"},
      {name:"Ordinateur portable Dell Inspiron", price:350000, image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=400&q=80"},
      {name:"Imprimante laser HP", price:150000, image:"https://images.unsplash.com/photo-1587825140708-c35f6d1ee1a0?auto=format&fit=crop&w=400&q=80"},
    ],
    "Matériel": [
      {name:"Projecteur Epson", price:250000, image:"https://images.unsplash.com/photo-1584634731339-b471e5c6c14f?auto=format&fit=crop&w=400&q=80"},
      {name:"Sac pour ordinateur portable", price:35000, image:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=400&q=80"},
      {name:"Disque dur externe WD 1To", price:45000, image:"https://images.unsplash.com/photo-1587825140708-c35f6d1ee1a0?auto=format&fit=crop&w=400&q=80"},
      {name:"Routeur Wi-Fi TP-Link", price:40000, image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=400&q=80"},
      {name:"Clé USB SanDisk 64Go", price:15000, image:"https://images.unsplash.com/photo-1519744792095-2f2205e87b6f?auto=format&fit=crop&w=400&q=80"},
    ],
    "Librairie": [
      {name:"Cahier A4 96 pages", price:1200, image:"https://images.unsplash.com/photo-1587614382346-4a75b1d8a3c6?auto=format&fit=crop&w=400&q=80"},
      {name:"Stylo bille BIC", price:300, image:"https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=400&q=80"},
      {name:"Bloc-notes Leuchtturm", price:8000, image:"https://images.unsplash.com/photo-1587614382346-4a75b1d8a3c6?auto=format&fit=crop&w=400&q=80"},
      {name:"Livre de marketing digital", price:15000, image:"https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?auto=format&fit=crop&w=400&q=80"},
      {name:"Agrafeuse Kangaro", price:4500, image:"https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=400&q=80"},
    ]
  };

  let products = [];
  let prodId = 1;
  const categories = Object.keys(productTemplates);

  // Générer jusqu'à 400 articles en répétant les produits types avec variation prix
  while(products.length < 400){
    for(let cat of categories){
      for(let template of productTemplates[cat]){
        if(products.length >= 400) break;
        // Variante prix +/- 0-5000 FCFA aléatoire pour diversité
        const priceVariance = Math.floor(Math.random()*5000);
        products.push({
          id: prodId++,
          name: template.name,
          price: template.price + priceVariance,
          category: cat,
          image: template.image
        });
      }
    }
  }

  const productsContainer = document.getElementById('products');
  const cartItemsContainer = document.getElementById('cart-items');
  const cartCountSpan = document.getElementById('cart-count');
  const cartTotalDiv = document.getElementById('cart-total');
  const orderForm = document.getElementById('orderForm');
  const orderResponse = document.getElementById('orderResponse');
  const contactForm = document.getElementById('contactForm');
  const contactResponse = document.getElementById('contactResponse');

  let cart = {};

  function displayProducts(){
    let html = '';
    categories.forEach(cat => {
      html += `<h2 style="color:#004080; margin-top:40px;">${cat}</h2>`;
      html += `<div class="products">`;
      products.filter(p => p.category === cat).forEach(p => {
        html += `
          <div class="product-card" title="${p.name}">
            <img src="${p.image}" alt="${p.name}" loading="lazy" />
            <div class="product-name">${p.name}</div>
            <div class="product-price">${p.price.toLocaleString('fr-FR')} FCFA</div>
            <button class="btn-add" onclick="addToCart(${p.id})" aria-label="Ajouter ${p.name} au panier">Ajouter au panier</button>
          </div>`;
      });
      html += `</div>`;
    });
    productsContainer.innerHTML = html;
  }

  // Ajout dans panier ou incrémentation quantité
  function addToCart(id){
    if(cart[id]){
      cart[id].qty++;
    } else {
      const product = products.find(p => p.id === id);
      cart[id] = {...product, qty:1};
    }
    updateCartUI();
  }

  // Supprimer un produit du panier
  function removeFromCart(id){
    delete cart[id];
    updateCartUI();
  }

  // Modifier quantité (+1 ou -1)
  function changeQty(id, delta){
    if(cart[id]){
      cart[id].qty += delta;
      if(cart[id].qty <= 0){
        delete cart[id];
      }
      updateCartUI();
    }
  }

  function updateCartUI(){
    let html = '';
    let total = 0;
    let count = 0;
    for(const id in cart){
      const item = cart[id];
      const subTotal = item.price * item.qty;
      total += subTotal;
      count += item.qty;
      html += `
        <div class="cart-item">
          <div class="cart-item-name" title="${item.name}">${item.name}</div>
          <div class="cart-item-qty-controls" aria-label="Contrôles quantité pour ${item.name}">
            <button onclick="changeQty(${id}, -1)" title="Réduire la quantité">−</button>
            <span class="cart-item-qty">${item.qty}</span>
            <button onclick="changeQty(${id}, 1)" title="Augmenter la quantité">+</button>
          </div>
          <div class="cart-item-price">${subTotal.toLocaleString('fr-FR')} FCFA</div>
          <button class="btn-remove" onclick="removeFromCart(${id})" aria-label="Retirer ${item.name} du panier" title="Retirer">×</button>
        </div>`;
    }
    if(count === 0){
      html = '<p>Votre panier est vide.</p>';
      cartTotalDiv.style.display = 'none';
      orderForm.style.display = 'none';
    } else {
      cartTotalDiv.style.display = 'block';
      orderForm.style.display = 'block';
      cartTotalDiv.textContent = `Total : ${total.toLocaleString('fr-FR')} FCFA`;
    }
    cartItemsContainer.innerHTML = html;
    cartCountSpan.textContent = count;
  }

  function toggleCart(){
    const cartElem = document.getElementById('cart');
    if(cartElem.style.display === 'none'){
      cartElem.style.display = 'block';
      window.scrollTo({top:0, behavior:'smooth'});
    } else {
      cartElem.style.display = 'none';
    }
  }

  // Gestion de la commande
  orderForm.addEventListener('submit', function(e){
    e.preventDefault();
    if(Object.keys(cart).length === 0){
      orderResponse.style.color = 'red';
      orderResponse.textContent = "Votre panier est vide, ajoutez des produits avant de commander.";
      return;
    }
    const data = {
      prenom: orderForm.firstName.value.trim(),
      nom: orderForm.lastName.value.trim(),
      email: orderForm.email.value.trim(),
      ville: orderForm.ville.value,
      paiement: orderForm.payment.value,
      panier: cart
    };
    if(!data.prenom || !data.nom || !data.email || !data.ville || !data.paiement){
      orderResponse.style.color = 'red';
      orderResponse.textContent = "Veuillez remplir tous les champs du formulaire de commande.";
      return;
    }
    orderResponse.style.color = 'green';
    orderResponse.textContent = `Merci ${data.prenom}, votre commande a été prise en compte ! Un email de confirmation sera envoyé à ${data.email}.`;
    // Réinitialisation panier et formulaire
    cart = {};
    updateCartUI();
    orderForm.reset();
  });

  // Gestion du formulaire contact services marketing
  contactForm.addEventListener('submit', function(e){
    e.preventDefault();
    const nom = contactForm.contactName.value.trim();
    const email = contactForm.contactEmail.value.trim();
    const message = contactForm.contactMessage.value.trim();
    if(!nom || !email || !message){
      contactResponse.style.color = 'red';
      contactResponse.textContent = "Merci de remplir tous les champs du formulaire de contact.";
      return;
    }
    contactResponse.style.color = 'green';
    contactResponse.textContent = `Merci ${nom}, votre demande a bien été envoyée. Nous vous contacterons bientôt.`;
    contactForm.reset();
  });

  // Initialisation
  displayProducts();
  updateCartUI();
</script>

<footer style="padding:20px; text-align:center; background:#3399ff; color:#fff; font-weight:700;">
  &copy; 2025 Boris Shop - Marketing & Communication Digital - Tous droits réservés
</footer>

</body>
</html>
