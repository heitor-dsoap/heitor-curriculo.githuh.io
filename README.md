<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo - Heitor Concelso Mendes Cruz de Souza Costa</title>
  <style>
    :root {
      --navy: #163a63;
      --blue: #24649a;
      --pale: #eaf2f8;
      --ink: #243447;
      --muted: #5d6b78;
      --line: #d7e1ea;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px;
      background: #eef2f6;
      color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.5;
    }
    .resume {
      width: 100%;
      max-width: 850px;
      margin: 0 auto;
      background: #fff;
      box-shadow: 0 8px 28px rgba(20, 45, 70, .12);
      display: grid;
      grid-template-columns: 265px 1fr;
      min-height: 900px;
    }
    aside {
      background: var(--navy);
      color: #fff;
      padding: 38px 27px;
    }
    main { padding: 42px 38px; }
    h1 {
      margin: 0 0 10px;
      color: #fff;
      font-size: 25px;
      line-height: 1.18;
      overflow-wrap: anywhere;
    }
    .side-rule {
      width: 48px;
      height: 3px;
      background: #8fc2e8;
      margin: 19px 0 26px;
    }
    .contact-label, h2 {
      text-transform: uppercase;
      letter-spacing: 1.4px;
      font-size: 13px;
      font-weight: 700;
    }
    .contact-label { color: #b9d8ef; margin: 0 0 14px; }
    .contact-item {
      margin: 0 0 16px;
      font-size: 13px;
      overflow-wrap: anywhere;
    }
    .contact-item strong {
      display: block;
      color: #b9d8ef;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: .8px;
      margin-bottom: 3px;
    }
    .eyebrow {
      color: var(--blue);
      text-transform: uppercase;
      font-size: 12px;
      letter-spacing: 2px;
      font-weight: 700;
      margin: 0 0 10px;
    }
    .intro {
      color: var(--muted);
      margin: 0 0 32px;
      font-size: 15px;
    }
    section { margin: 0 0 29px; }
    h2 {
      color: var(--navy);
      margin: 0 0 13px;
      padding-bottom: 9px;
      border-bottom: 2px solid var(--line);
    }
    .entry { margin: 0 0 15px; }
    .entry-title {
      font-weight: 700;
      color: #1d3348;
      margin: 0 0 3px;
    }
    .entry-detail {
      margin: 0;
      color: var(--muted);
      font-size: 14px;
    }
    .date {
      color: var(--blue);
      font-size: 13px;
      font-weight: 700;
      margin: 2px 0 5px;
    }
    ul {
      margin: 7px 0 0;
      padding-left: 19px;
      color: var(--muted);
      font-size: 14px;
    }
    .about {
      background: var(--pale);
      border-left: 3px solid var(--blue);
      padding: 14px 16px;
      color: #405467;
      font-size: 14px;
      margin: 0;
    }
    @media (max-width: 650px) {
      body { padding: 0; background: #fff; }
      .resume { display: block; box-shadow: none; }
      aside, main { padding: 30px 25px; }
      h1 { max-width: 520px; }
    }
    @media print {
      body { padding: 0; background: #fff; }
      .resume { max-width: none; box-shadow: none; min-height: 0; }
      aside { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
    }
  </style>
</head>
<body>
  <article class="resume">
    <aside>
      <h1>HEITOR CONCELSO MENDES CRUZ DE SOUZA COSTA</h1>
      <div class="side-rule"></div>

      <p class="contact-label">Contato</p>
      <p class="contact-item">
        <strong>Endereço</strong>
        Rua Alfredo Pinto, n 42
      </p>
      <p class="contact-item">
        <strong>Telefone</strong>
        (47) 98892-6780
      </p>
      <p class="contact-item">
        <strong>E-mail</strong>
        heitormendesmcsc@gmail.com
      </p>
    </aside>

    <main>
      <p class="eyebrow">Currículo</p>
      <p class="intro">Estudante em formação, com interesse em desenvolver habilidades e adquirir conhecimentos no ambiente de trabalho.</p>

      <section>
        <h2>Objetivo</h2>
        <p class="entry-detail">Busco uma vaga de menor aprendiz para aperfeiçoar cada vez mais minhas habilidades no trabalho e adquirir mais conhecimentos na área de trabalho.</p>
      </section>

      <section>
        <h2>Experiência profissional</h2>
        <div class="entry">
          <p class="entry-title">METISA</p>
          <p class="date">Janeiro de 2026 – Dezembro de 2026</p>
        </div>
      </section>

      <section>
        <h2>Formação acadêmica</h2>
        <div class="entry">
          <p class="entry-title">Ensino Fundamental</p>
          <p class="entry-detail">Completo</p>
        </div>
        <div class="entry">
          <p class="entry-title">Ensino Médio</p>
          <p class="entry-detail">1º ano cursando Administração — CEDUP Timbó</p>
        </div>
        <div class="entry">
          <p class="entry-title">Automação em Eletricidade Industrial</p>
          <p class="entry-detail">Cursando</p>
        </div>
      </section>

      <section>
        <h2>Sobre mim</h2>
        <p class="about">Sou um estudante do curso Automação em Eletricidade Industrial, estudo no ensino médio no CEDUP TIMBÓ (ADMINISTRAÇÃO), atleta de Basquete, Vôlei e Futebol.</p>
      </section>
    </main>
  </article>
</body>
</html>
