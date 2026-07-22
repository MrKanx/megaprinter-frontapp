<script setup lang="ts">
// EAT - Gastronomía & Alimentación Corporativa
</script>

<template>
  <div class="smooth-scroll-wrapper">
    <!-- HERO SECTION MODERNO -->
    <section class="hero">
      <div class="hero-bg" style="background-image: url('/images/corporate_hero.png');"></div>
      <div class="hero-overlay"></div>
      
      <nav class="nav">
        <div class="logo">
          <span class="logo-symbol">EAT</span>
          <span class="logo-tag">CORPORATIVO</span>
        </div>
        <a href="#contacto" class="btn-contact">Información & Contacto</a>
      </nav>

      <div class="hero-content">
        <div class="badge-pill">
          <span class="pulse-dot"></span>
          INGENIERÍA DE BIENESTAR ALIMENTARIO &bull; MÉTODO EAT
        </div>

        <div class="title-container">
          <h1 class="display-title">
            EAT <span class="gradient-text">CORPORATIVO</span>
          </h1>
        </div>

        <p class="hero-subtitle">
          Alimentación a gran escala para empresas con criterio científico, menú adaptativo estilo buffet de 4 tiempos y sazón real de hogar. Diseñado para equipos de 15 o más colaboradores.
        </p>

        <!-- KPI METRICS INFORMATIVOS -->
        <div class="hero-kpis">
          <div class="kpi-item">
            <span class="kpi-num">98%</span>
            <span class="kpi-txt">Satisfacción Auditada</span>
          </div>
          <div class="kpi-sep"></div>
          <div class="kpi-item">
            <span class="kpi-num">0%</span>
            <span class="kpi-txt">Ausentismo por Malestar</span>
          </div>
          <div class="kpi-sep"></div>
          <div class="kpi-item">
            <span class="kpi-num">-35%</span>
            <span class="kpi-txt">Desperdicio de Comida</span>
          </div>
        </div>
      </div>

      <div class="scroll-indicator">
        <div class="mouse"></div>
        <span>Desliza para explorar</span>
      </div>
    </section>

    <!-- MARQUEE DE MODERNA CINTA -->
    <div class="marquee-container">
      <div class="marquee">
        <span>EAT CORPORATE FOOD FLOW &mdash; MAPEO DE PERFIL BIOLÓGICO Y ALERGIAS &mdash; MENÚ BUFFET ADAPTATIVO 4 TIEMPOS &mdash; CONTROL LOGÍSTICO TÉRMICO &mdash; DESPERDICIO CERO &mdash; 98% SATISFACCIÓN EN AUDITORÍAS &mdash; </span>
        <span>EAT CORPORATE FOOD FLOW &mdash; MAPEO DE PERFIL BIOLÓGICO Y ALERGIAS &mdash; MENÚ BUFFET ADAPTATIVO 4 TIEMPOS &mdash; CONTROL LOGÍSTICO TÉRMICO &mdash; DESPERDICIO CERO &mdash; 98% SATISFACCIÓN EN AUDITORÍAS &mdash; </span>
      </div>
    </div>

    <!-- PORTFOLIO / GALLERY (PROPUESTA METODOLÓGICA EAT) -->
    <section class="gallery">
      <div class="gallery-header">
        <div>
          <span class="section-tag">METODOLOGÍA DE ALTO RENDIMIENTO</span>
          <h2 class="section-title">NUESTRA <span class="gradient-text">PROPUESTA</span></h2>
        </div>
        <p class="section-desc">Transformamos el almuerzo corporativo de un gasto logístico tolerable a una herramienta estratégica que potencia la salud, la motivación y la productividad del equipo.</p>
      </div>

      <div class="gallery-grid">
        <!-- PILAR 1 -->
        <div class="gallery-item large">
          <div class="image-wrapper">
            <img src="/images/biological_profile.png" alt="Mapeo Biológico y Alergias" />
            <div class="item-overlay">
              <span class="pillar-badge">PILAR 01</span>
              <h3>Mapeo de Perfil Biológico & Alergias</h3>
              <p>Levantamiento técnico de intolerancias a la lactosa, alergias al gluten, diabetes, hipertensión y vegetarianismo. Matriz de seguridad sin contaminación cruzada y blindaje para RRHH.</p>
            </div>
          </div>
        </div>

        <!-- PILAR 2 -->
        <div class="gallery-item">
          <div class="image-wrapper">
            <img src="/images/adaptive_buffet.png" alt="Menú Buffet 4 Tiempos" />
            <div class="item-overlay">
              <span class="pillar-badge">PILAR 02</span>
              <h3>Menú Buffet Adaptativo 4 Tiempos</h3>
              <p>Sopa, segundo plato, jugo natural y postre servidos estilo buffet en instalaciones con sazón casera real, permitiendo a cada colaborador armar su plato.</p>
            </div>
          </div>
        </div>

        <!-- PILAR 3 -->
        <div class="gallery-item wide">
          <div class="image-wrapper">
            <img src="/images/thermal_logistics.png" alt="Logística Térmica & Desperdicio Cero" />
            <div class="item-overlay">
              <span class="pillar-badge">PILAR 03</span>
              <h3>Logística Térmica & Control Desperdicio Cero</h3>
              <p>Cadena de control de temperatura sostenida que preserva frescura, reduce el desperdicio de alimentos hasta un 35% y erradica bajas vespertinas de productividad.</p>
            </div>
          </div>
        </div>

        <!-- AUDITED CASE BANNER -->
        <div class="case-card-banner">
          <div class="case-badge">CASO REAL AUDITADO &bull; PLANTA DE 80+ COLABORADORES</div>
          <blockquote class="case-quote">
            "Pasamos de la improvisación a la ejecución perfecta. La satisfacción interna subió al <strong>98% en la primera auditoría</strong> y el ausentismo vespertino por malestar estomacal se redujo a <strong>cero</strong>. Comida masiva con criterio científico y sazón de hogar."
          </blockquote>
          <div class="case-author">&mdash; Director de Operaciones y Talento Humano</div>
        </div>
      </div>
    </section>

    <!-- FOOTER LEGAL Y DATOS DEL NEGOCIO (CON DISEÑO MODERNO) -->
    <footer id="contacto" class="legal-footer">
      <div class="footer-grid">
        <!-- BRANDING & CONTACTO -->
        <div class="footer-col brand-col">
          <h2 class="footer-logo">EAT <small>CORPORATIVO</small></h2>
          <p class="brand-desc">Ingeniería de Bienestar Alimentario Empresarial en Ecuador.</p>
          <div class="contact-card">
            <p><strong>Correo Oficial:</strong> <span class="contact-val">jldiaz@outlook.com</span></p>
            <p><strong>Teléfono Fijo:</strong> <span class="contact-val">042552918</span></p>
            <p><strong>Celular / WhatsApp:</strong> <span class="contact-val">0996892127</span></p>
          </div>
          <p class="copyright">&copy; 2026 JOSÉ LUIS DÍAZ VILLA. Todos los derechos reservados.</p>
        </div>

        <!-- RESUMEN TRIBUTARIO SRI -->
        <div class="footer-col legal-data">
          <h4>Ficha Tributaria y Registro SRI</h4>
          <div class="data-grid">
            <div class="data-item">
              <span class="label">Propietario / Razón</span>
              <span class="value font-bold">JOSÉ LUIS DÍAZ VILLA</span>
            </div>
            <div class="data-item">
              <span class="label">Cédula / Licencia</span>
              <span class="value font-mono">0916037955</span>
            </div>
            <div class="data-item">
              <span class="label">Número de RUC</span>
              <span class="value font-mono text-emerald">0916037955001</span>
            </div>
            <div class="data-item">
              <span class="label">Régimen SRI</span>
              <span class="value">RIMPE - Negocio Popular</span>
            </div>
            <div class="data-item">
              <span class="label">Obligado Contabilidad</span>
              <span class="value">NO</span>
            </div>
            <div class="data-item">
              <span class="label">Inicio Actividades</span>
              <span class="value">06 / 02 / 2007</span>
            </div>
            <div class="data-item span-2">
              <span class="label">Actividad SRI Principal</span>
              <span class="value">Elaboración de otras comidas preparadas y servicios de alimentación empresarial</span>
            </div>
            <div class="data-item span-2">
              <span class="label">Código Certificado RUC</span>
              <span class="value font-mono">RCR1783459539874208 (Emisión 07/Jul/2026 - 16:25)</span>
            </div>
          </div>
        </div>

        <!-- UBICACIÓN & TIENDA -->
        <div class="footer-col address-col">
          <h4>Domicilio Tributario</h4>
          <div class="address-card">
            <p><strong>Ubicación:</strong> Guayas / Guayaquil / Tarqui</p>
            <p>Barrio Kennedy Norte, Av. Francisco de Orellana N.º 001 e Intersección Justino Cornejo. Edificio World Trade Center, Bloque CC Milenium Gallery, Local 103, Piso 1, Manzana 111.</p>
            <p class="ref-text"><strong>Referencia:</strong> Junto al edificio del SRI, diagonal al Ministerio del Litoral.</p>
          </div>
          <div class="tax-badges">
            <span class="badge active">RUC Activo</span>
            <span class="badge">RIMPE</span>
            <span class="badge">E-Commerce & Físico</span>
            <span class="badge">Licencia Cat. B</span>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p class="developer-credit">
          Sistema Informativo EAT &bull; Desarrollado por <a href="https://github.com/MrKanx" target="_blank" rel="noopener noreferrer">Kankox</a>
        </p>
      </div>
    </footer>
  </div>
</template>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;700;800;900&family=Inter:wght@300;400;500;600;700&display=swap');

$font-display: 'Outfit', sans-serif;
$font-body: 'Inter', sans-serif;

// Modern Fresh Gastronomy Palette
$color-bg: #090d16; // Deep obsidian slate
$color-surface: #111726; // Dark navy surface
$color-card: #182033; // Deep navy card
$color-text: #f8fafc; // Off-white text
$color-muted: #94a3b8; // Muted slate

// Accents
$color-emerald: #10b981; // Fresh emerald green
$color-emerald-light: #34d399;
$color-gold: #f59e0b; // Vibrant amber gold
$color-gold-light: #fbbf24;
$color-cyan: #06b6d4; // Electric cyan

.smooth-scroll-wrapper {
  background-color: $color-bg;
  color: $color-text;
  font-family: $font-body;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* HERO SECTION MODERNO */
.hero {
  position: relative;
  min-height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 2.5rem 4rem;
  box-sizing: border-box;
  overflow: hidden;

  .hero-bg {
    position: absolute;
    inset: 0;
    background-size: cover;
    background-position: center;
    transform: scale(1.03);
    filter: brightness(0.55);
    animation: slowZoom 25s infinite alternate linear;
    z-index: 1;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(180deg, rgba($color-bg, 0.65) 0%, rgba($color-bg, 0.95) 85%, $color-bg 100%);
    z-index: 2;
  }

  .nav {
    position: relative;
    z-index: 10;
    display: flex;
    justify-content: space-between;
    align-items: center;

    .logo {
      display: flex;
      align-items: center;
      gap: 0.6rem;

      .logo-symbol {
        font-family: $font-display;
        font-weight: 900;
        font-size: 1.8rem;
        background: linear-gradient(135deg, $color-emerald, $color-gold);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
      }

      .logo-tag {
        font-family: $font-display;
        font-weight: 800;
        font-size: 0.8rem;
        letter-spacing: 0.15em;
        color: rgba(255, 255, 255, 0.8);
        background: rgba(255, 255, 255, 0.08);
        padding: 0.2rem 0.6rem;
        border-radius: 4px;
        border: 1px solid rgba(255, 255, 255, 0.1);
      }
    }

    .btn-contact {
      border: 1px solid rgba($color-emerald, 0.4);
      background: rgba($color-emerald, 0.1);
      padding: 0.75rem 1.6rem;
      border-radius: 50px;
      color: #fff;
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      transition: all 0.3s ease;
      backdrop-filter: blur(8px);

      &:hover {
        background: $color-emerald;
        color: #000;
        border-color: $color-emerald;
        box-shadow: 0 0 20px rgba($color-emerald, 0.4);
      }
    }
  }

  .hero-content {
    position: relative;
    z-index: 10;
    margin-top: 5vh;
    margin-bottom: 5vh;
    max-width: 1100px;

    .badge-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.6rem;
      background: rgba($color-gold, 0.12);
      border: 1px solid rgba($color-gold, 0.3);
      color: $color-gold;
      padding: 0.4rem 1.1rem;
      border-radius: 50px;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      margin-bottom: 1.75rem;

      .pulse-dot {
        width: 8px;
        height: 8px;
        background: $color-gold;
        border-radius: 50%;
        box-shadow: 0 0 10px $color-gold;
      }
    }

    .title-container {
      margin-bottom: 1.5rem;

      .display-title {
        font-family: $font-display;
        font-size: clamp(2.4rem, 6.5vw, 5.2rem);
        font-weight: 900;
        line-height: 1.1;
        margin: 0;
        text-transform: uppercase;
        letter-spacing: -0.02em;
        word-break: break-word;
        overflow: visible;

        .gradient-text {
          background: linear-gradient(135deg, $color-emerald-light 0%, $color-emerald 40%, $color-gold 100%);
          -webkit-background-clip: text;
          -webkit-text-fill-color: transparent;
        }
      }
    }

    .hero-subtitle {
      font-size: clamp(1.05rem, 1.8vw, 1.3rem);
      font-weight: 400;
      color: #cbd5e1;
      line-height: 1.65;
      max-width: 850px;
      margin-bottom: 2.5rem;
    }

    .hero-kpis {
      display: inline-flex;
      align-items: center;
      gap: 1.75rem;
      background: rgba($color-surface, 0.8);
      border: 1px solid rgba(255, 255, 255, 0.1);
      padding: 1rem 1.75rem;
      border-radius: 16px;
      backdrop-filter: blur(12px);

      .kpi-item {
        display: flex;
        flex-direction: column;
        
        .kpi-num {
          font-family: $font-display;
          font-size: 1.6rem;
          font-weight: 800;
          color: $color-emerald-light;
          line-height: 1;
        }
        .kpi-txt {
          font-size: 0.75rem;
          color: $color-muted;
          font-weight: 600;
          text-transform: uppercase;
          margin-top: 0.2rem;
        }
      }

      .kpi-sep {
        width: 1px;
        height: 30px;
        background: rgba(255, 255, 255, 0.1);
      }
    }
  }

  .scroll-indicator {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.78rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    opacity: 0.7;

    .mouse {
      width: 20px;
      height: 30px;
      border: 1px solid white;
      border-radius: 10px;
      position: relative;

      &::after {
        content: '';
        position: absolute;
        top: 5px;
        left: 50%;
        transform: translateX(-50%);
        width: 2px;
        height: 5px;
        background: white;
        border-radius: 2px;
        animation: scrollWheel 2s infinite ease-in-out;
      }
    }
  }
}

/* MARQUEE */
.marquee-container {
  padding: 1.5rem 0;
  background: #070a12;
  border-top: 1px solid rgba($color-emerald, 0.2);
  border-bottom: 1px solid rgba($color-emerald, 0.2);
  color: #fff;
  overflow: hidden;
  white-space: nowrap;

  .marquee {
    display: inline-block;
    animation: marqueeMove 25s linear infinite;
    
    span {
      font-family: $font-display;
      font-weight: 800;
      font-size: 1.25rem;
      padding-right: 2rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      background: linear-gradient(90deg, $color-emerald-light, $color-gold);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
  }
}

/* GALLERY / PROPUESTA EAT */
.gallery {
  padding: 7vw 4rem;

  .gallery-header {
    margin-bottom: 4rem;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 2rem;
    flex-wrap: wrap;

    .section-tag {
      font-size: 0.8rem;
      font-weight: 800;
      letter-spacing: 0.15em;
      color: $color-emerald;
      display: block;
      margin-bottom: 0.5rem;
    }

    .section-title {
      font-family: $font-display;
      font-size: clamp(2.5rem, 6vw, 4.5rem);
      font-weight: 900;
      line-height: 0.95;
      margin: 0;

      .gradient-text {
        color: $color-gold;
      }
    }

    .section-desc {
      max-width: 450px;
      font-size: 1.05rem;
      color: $color-muted;
      line-height: 1.6;
    }
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 2rem;

    .gallery-item {
      position: relative;
      overflow: hidden;
      border-radius: 20px;
      cursor: pointer;
      aspect-ratio: 4 / 3;
      border: 1px solid rgba(255, 255, 255, 0.08);

      &.large {
        grid-column: span 7;
        aspect-ratio: 16 / 10;
      }
      &.wide {
        grid-column: span 12;
        aspect-ratio: 21 / 9;
        margin-top: 2rem;
      }
      &:not(.large):not(.wide) {
        grid-column: span 5;
        aspect-ratio: 16 / 10;
      }

      .image-wrapper {
        width: 100%;
        height: 100%;
        position: relative;

        img {
          width: 100%;
          height: 100%;
          object-fit: cover;
          transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .item-overlay {
          position: absolute;
          inset: 0;
          background: linear-gradient(to top, rgba($color-bg, 0.95) 15%, rgba(0,0,0,0.3) 100%);
          display: flex;
          flex-direction: column;
          justify-content: flex-end;
          padding: 2.25rem;
          opacity: 0.9;
          transition: opacity 0.4s ease;

          .pillar-badge {
            font-size: 0.75rem;
            font-weight: 800;
            letter-spacing: 0.12em;
            color: $color-gold;
            margin-bottom: 0.4rem;
          }

          h3 {
            font-family: $font-display;
            font-size: 1.75rem;
            font-weight: 800;
            margin: 0 0 0.5rem;
            color: #fff;
          }
          p {
            margin: 0;
            font-size: 0.95rem;
            color: #cbd5e1;
            line-height: 1.5;
          }
        }
      }

      &:hover {
        border-color: rgba($color-emerald, 0.4);
        box-shadow: 0 15px 35px rgba(0,0,0,0.6);

        .image-wrapper img {
          transform: scale(1.05);
        }
      }
    }

    .case-card-banner {
      grid-column: span 12;
      margin-top: 2rem;
      background: linear-gradient(135deg, rgba($color-surface, 0.9) 0%, rgba($color-card, 0.9) 100%);
      border: 1px solid rgba($color-emerald, 0.3);
      border-radius: 20px;
      padding: 3rem;
      position: relative;
      overflow: hidden;

      .case-badge {
        font-size: 0.75rem;
        font-weight: 800;
        letter-spacing: 0.12em;
        color: $color-emerald-light;
        margin-bottom: 1rem;
      }

      .case-quote {
        font-size: 1.2rem;
        line-height: 1.7;
        color: #f1f5f9;
        margin: 0 0 1.25rem;
        font-style: italic;

        strong {
          color: $color-gold;
        }
      }

      .case-author {
        font-family: $font-display;
        font-weight: 700;
        font-size: 0.95rem;
        color: $color-muted;
      }
    }
  }
}

/* FOOTER */
.legal-footer {
  background: darken($color-bg, 2%);
  padding: 5rem 4rem 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);

  .footer-grid {
    display: grid;
    grid-template-columns: 1.2fr 1.6fr 1.2fr;
    gap: 3.5rem;

    .footer-col {
      h4 {
        font-family: $font-display;
        font-size: 1.2rem;
        margin-bottom: 1.5rem;
        color: #fff;
        font-weight: 800;
      }
    }

    .brand-col {
      .footer-logo {
        font-family: $font-display;
        font-size: 2rem;
        font-weight: 900;
        margin: 0 0 0.5rem;
        background: linear-gradient(90deg, $color-emerald-light, $color-gold);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;

        small {
          font-size: 0.9rem;
          color: #fff;
          font-weight: 600;
        }
      }

      .brand-desc {
        color: $color-muted;
        font-size: 0.88rem;
        margin-bottom: 1.5rem;
      }

      .contact-card {
        background: rgba(255, 255, 255, 0.04);
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 12px;
        padding: 1.25rem;
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
        font-size: 0.9rem;

        p {
          margin: 0;
          display: flex;
          align-items: center;
          justify-content: space-between;
          flex-wrap: wrap;
          gap: 0.4rem;
        }

        .contact-val {
          color: $color-emerald-light;
          font-weight: 700;
          padding: 0.2rem 0.5rem;
          border-radius: 6px;
          background: rgba($color-emerald, 0.08);
          border: 1px solid rgba($color-emerald, 0.15);
          cursor: default;
          user-select: text;
        }
      }

      .copyright {
        margin-top: 2rem;
        font-size: 0.78rem;
        color: $color-muted;
      }
    }

    .legal-data {
      .data-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 1.25rem 1.5rem;
        
        .data-item {
          display: flex;
          flex-direction: column;

          &.span-2 {
            grid-column: span 2;
          }

          .label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: $color-muted;
            margin-bottom: 0.2rem;
          }

          .value {
            font-size: 0.88rem;
            color: #e2e8f0;

            &.font-mono {
              font-family: monospace;
              letter-spacing: 0.03em;
            }

            &.font-bold {
              font-weight: 700;
            }

            &.text-emerald {
              color: $color-emerald-light;
              font-weight: 700;
            }
          }
        }
      }
    }

    .address-col {
      .address-card {
        background: rgba(255, 255, 255, 0.03);
        border: 1px solid rgba(255, 255, 255, 0.08);
        border-radius: 12px;
        padding: 1.25rem;
        font-size: 0.85rem;
        line-height: 1.6;
        color: $color-muted;

        p {
          margin: 0 0 0.5rem;
          &:last-child { margin-bottom: 0; }
        }

        .ref-text {
          color: $color-gold;
          font-weight: 500;
        }
      }

      .tax-badges {
        display: flex;
        gap: 0.5rem;
        margin-top: 1.5rem;
        flex-wrap: wrap;

        .badge {
          font-size: 0.7rem;
          padding: 0.3rem 0.6rem;
          border: 1px solid rgba(255, 255, 255, 0.15);
          border-radius: 6px;
          color: $color-muted;
          text-transform: uppercase;
          letter-spacing: 0.05em;

          &.active {
            border-color: rgba($color-emerald, 0.4);
            background: rgba($color-emerald, 0.1);
            color: $color-emerald-light;
            font-weight: 700;
          }
        }
      }
    }
  }

  .footer-bottom {
    margin-top: 3rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    text-align: center;

    .developer-credit {
      font-size: 0.8rem;
      color: #666;

      a {
        color: #999;
        text-decoration: underline;

        &:hover {
          color: #fff;
        }
      }
    }
  }
}

/* ANIMATIONS */
@keyframes slowZoom {
  0% { transform: scale(1); }
  100% { transform: scale(1.06); }
}
@keyframes scrollWheel {
  0% { transform: translate(-50%, 0); opacity: 1; }
  100% { transform: translate(-50%, 15px); opacity: 0; }
}
@keyframes marqueeMove {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

/* RESPONSIVE */
@media (max-width: 1024px) {
  .hero { padding: 2rem; }
  .gallery { padding: 5vw 2rem; }
  
  .legal-footer .footer-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .gallery .gallery-grid {
    .gallery-item {
      &.large, &.wide, &:not(.large):not(.wide) {
        grid-column: span 12;
        margin-top: 0;
        aspect-ratio: 16 / 10;
      }
    }
  }
}
</style>
