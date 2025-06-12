<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contatti - Sergiu Svet</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      padding: 20px;
      margin: 0;
    }

    .logo-container {
      text-align: center;
      margin-bottom: 20px;
    }

    .logo-container img {
      max-width: 200px;
      height: auto;
    }

    .contact-info {
      max-width: 100%;
      margin: 0 auto;
    }

    .icon {
      margin-right: 8px;
    }

    .contact-item {
      margin: 12px 0;
    }

    a {
      color: #0066cc;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    @media (max-width: 600px) {
      body {
        padding: 15px;
      }

      .logo-container img {
        max-width: 150px;
      }

      .contact-item {
        font-size: 1rem;
      }
    }
  </style>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
</head>
<body>
  <div class="logo-container">
    <img src="https://messersi.com/static/ima/logo_messersi.svg" alt="Logo Messersì">
  </div>

  <div class="contact-info">
    <p><strong>Sergiu Svet</strong></p>
    <p>Messersi Packaging S.r.l.</p>
    <p>Via I Maggio, 8, 60010 Barbara AN</p>

    <p class="contact-item">
      <i class="fas fa-phone icon"></i> +39 071 96386 266
    </p>
    <p class="contact-item">
      <i class="fas fa-mobile-alt icon"></i> +39 335 181 6736
    </p>
    <p class="contact-item">
      <a href="https://wa.me/393351816736" target="_blank">
        <i class="fab fa-whatsapp icon"></i>Chatta su WhatsApp
      </a>
    </p>
    <p class="contact-item">
      <a href="mailto:sergiosvet@messersi.com">
        <i class="fas fa-envelope icon"></i>sergiosvet@messersi.com
      </a>
    </p>
    <p class="contact-item">
      <a href="https://www.messersi.com" target="_blank">
        <i class="fas fa-globe icon"></i>www.messersi.com
      </a>
    </p>
  </div>
</body>
</html>
