import React from 'react';
import './WelcomePage.css';

const WelcomePage = () => {
  return (
    <div className="welcome-page-container">
      <header className="welcome-header">
        <img
          src="https://messersi.com/static/ima/logo_messersi.svg"
          alt="Messersi Logo"
          className="welcome-logo"
        />
      </header>
      <main className="welcome-content">
        <h1>Benvenuto nella sezione Contatti</h1>
        <p>
          Siamo lieti di darti il benvenuto! Qui puoi trovare tutte le informazioni per contattarci.
        </p>
      </main>
    </div>
  );
};

export default WelcomePage;

