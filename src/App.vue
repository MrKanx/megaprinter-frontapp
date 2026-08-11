<script setup lang="ts">
// DISEÑO Y FABRICACIÓN DE MODULARES DISFAMOSA S.A.
// Desde 1996 - Guayaquil, Ecuador
</script>

<template>
  <div class="megaprinter-wrapper">
    <!-- NAVEGACIÓN -->
    <header class="header">
      <div class="header-container">
        <div class="logo">
          <span class="logo-main">MEGAPRINTER</span>
          <span class="logo-sub">TECNOLOGÍA & SERVICIO TÉCNICO</span>
        </div>
        <a href="https://wa.me/593998028318" target="_blank" rel="noopener noreferrer" class="nav-cta">Contáctanos</a>
      </div>
    </header>

    <!-- HERO SECTION -->
    <section class="hero">
      <div class="hero-bg" style="background-image: url('/images/printer_hero_bg.png');"></div>
      <div class="hero-overlay"></div>
      
      <div class="hero-content">
        <div class="badge-pill">
          <span class="pulse-dot"></span>
          GUAYAQUIL &bull; DURÁN &bull; ECUADOR
        </div>

        <h1 class="display-title">
          Soporte tecnológico <br />
          <span class="gradient-text">de alta precisión.</span>
        </h1>

        <p class="hero-subtitle">
          Especializados en la venta, mantenimiento y servicio técnico de equipos tecnológicos, con un enfoque principal en la reparación de impresoras y laptops. También ofrecemos suministros, repuestos originales y venta de equipos nuevos para oficinas y estudios.
        </p>

        <div class="hero-actions">
          <a href="https://wa.me/593998028318" target="_blank" rel="noopener noreferrer" class="btn-primary">Contáctanos</a>
          <a href="#servicios" class="btn-secondary">Nuestros Servicios</a>
        </div>
      </div>

      <div class="scroll-indicator">
        <div class="mouse"></div>
        <span>Explorar Servicios</span>
      </div>
    </section>

    <!-- MARQUEE INFORMATIVO -->
    <div class="marquee-container">
      <div class="marquee">
        <span>MEGAPRINTER &mdash; SERVICIO TÉCNICO ESPECIALIZADO &mdash; REPARACIÓN DE IMPRESORAS Y LAPTOPS &mdash; SUMINISTROS & REPUESTOS ORIGINALES &mdash; VENTA DE EQUIPOS NUEVOS &mdash; </span>
        <span>MEGAPRINTER &mdash; SERVICIO TÉCNICO ESPECIALIZADO &mdash; REPARACIÓN DE IMPRESORAS Y LAPTOPS &mdash; SUMINISTROS & REPUESTOS ORIGINALES &mdash; VENTA DE EQUIPOS NUEVOS &mdash; </span>
      </div>
    </div>

    <!-- SECCIÓN NUESTROS SERVICIOS (GALLERY) -->
    <section id="servicios" class="gallery">
      <div class="gallery-header">
        <div>
          <span class="section-tag">NUESTRA GAMA DE SOLUCIONES</span>
          <h2 class="section-title">Servicio <span class="gradient-text">Integral</span></h2>
        </div>
        <p class="section-desc">
          Mantenemos tu operatividad al máximo nivel. Ofrecemos asistencia calificada, repuestos garantizados y equipos diseñados para alta demanda.
        </p>
      </div>

      <div class="gallery-grid">
        <!-- 01 REPARACIÓN IMPRESORAS -->
        <div class="gallery-item large">
          <div class="image-wrapper">
            <img src="/images/tech_repair.png" alt="MegaPrinter - Soporte técnico y reparación de impresoras láser, inyección de tinta y plotters" />
            <div class="item-overlay">
              <span class="item-num">01</span>
              <h3>Reparación de Impresoras</h3>
              <p>Mantenimiento correctivo, limpieza de cabezales, solución de atascos de papel y calibración de sistemas láser e inyección.</p>
            </div>
          </div>
        </div>

        <!-- 02 SOPORTE LAPTOPS -->
        <div class="gallery-item">
          <div class="image-wrapper">
            <img src="/images/laptop_repair.png" alt="MegaPrinter - Reparación de laptops, mantenimiento de hardware y optimización de software" />
            <div class="item-overlay">
              <span class="item-num">02</span>
              <h3>Servicio Técnico de Laptops</h3>
              <p>Cambio de pantallas, teclados, baterías y optimización de sistemas operativos y hardware.</p>
            </div>
          </div>
        </div>

        <!-- 03 EQUIPOS NUEVOS -->
        <div class="gallery-item">
          <div class="image-wrapper">
            <img src="/images/office_tech.png" alt="MegaPrinter - Venta de computadoras y equipos de oficina nuevos" />
            <div class="item-overlay">
              <span class="item-num">03</span>
              <h3>Venta de Equipos Nuevos</h3>
              <p>Equipamiento tecnológico de alto rendimiento seleccionado para oficinas, estudios y creadores de contenido.</p>
            </div>
          </div>
        </div>

        <!-- 04 SUMINISTROS -->
        <div class="gallery-item large">
          <div class="image-wrapper">
            <img src="/images/supplies.png" alt="MegaPrinter - Tintas, tóners y suministros para impresoras" />
            <div class="item-overlay">
              <span class="item-num">04</span>
              <h3>Suministros y Consumibles</h3>
              <p>Tintas, tóners, cintas y papeles especiales de todas las marcas líderes del mercado para garantizar impresiones perfectas.</p>
            </div>
          </div>
        </div>

        <!-- 05 REPUESTOS ORIGINALES -->
        <div class="gallery-item wide">
          <div class="image-wrapper">
            <img src="/images/tech_parts.png" alt="MegaPrinter - Repuestos originales para equipos tecnológicos" />
            <div class="item-overlay">
              <span class="item-num">05</span>
              <h3>Repuestos Originales</h3>
              <p>Engranajes, cabezales, tarjetas lógicas, coolers y componentes certificados para garantizar la durabilidad de tus equipos.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- TRAYECTORIA -->
    <section class="story-section">
      <div class="story-container">
        <div class="story-year">
          <span class="year-num">2021</span>
          <span class="year-label">Inicio de Actividades</span>
        </div>
        <div class="story-details">
          <span class="section-tag">CONFIANZA Y PRECISIÓN</span>
          <h2 class="story-title">Líderes en soporte técnico</h2>
          <p class="story-text">
            Fundada en 2021 bajo el liderazgo de Selena Mercedes Mendoza Marcillo, MegaPrinter ha sido el socio tecnológico de confianza para decenas de oficinas, estudios y hogares en Guayaquil y Durán. Nos enfocamos en dar soluciones rápidas y duraderas para que tus actividades nunca se detengan.
          </p>
          <a href="https://wa.me/593998028318" target="_blank" rel="noopener noreferrer" class="story-link">Contáctanos ahora &rarr;</a>
        </div>
      </div>
    </section>

    <!-- CÓMO TRABAJAMOS -->
    <section class="steps-section">
      <div class="steps-header">
        <span class="section-tag">NUESTRO MÉTODO</span>
        <h2 class="section-title">Nuestro Proceso en 4 Pasos</h2>
      </div>

      <div class="steps-grid">
        <div class="step-card">
          <div class="step-num">01</div>
          <h3 class="step-title">Evaluación</h3>
          <p class="step-desc">Revisión exhaustiva por técnicos expertos para detectar la falla exacta de tu equipo.</p>
        </div>
        
        <div class="step-card">
          <div class="step-num">02</div>
          <h3 class="step-title">Propuesta</h3>
          <p class="step-desc">Presupuesto transparente y detallado de repuestos y mano de obra para tu aprobación.</p>
        </div>

        <div class="step-card">
          <div class="step-num">03</div>
          <h3 class="step-title">Reparación</h3>
          <p class="step-desc">Ejecución del servicio utilizando herramientas avanzadas y repuestos originales de fábrica.</p>
        </div>

        <div class="step-card">
          <div class="step-num">04</div>
          <h3 class="step-title">Garantía</h3>
          <p class="step-desc">Pruebas rigurosas de control de calidad antes de realizar la entrega final de tu equipo.</p>
        </div>
      </div>
    </section>

    <!-- CALL TO ACTION -->
    <section class="cta-section">
      <div class="cta-card">
        <h2 class="cta-title">¿Deseas más información sobre nosotros?</h2>
        <p class="cta-subtitle">Estamos disponibles para responder tus dudas y brindarte asesoramiento sobre nuestros servicios y suministros.</p>
        <a href="https://wa.me/593998028318" target="_blank" rel="noopener noreferrer" class="cta-btn">Consultar Información</a>
      </div>
    </section>

    <!-- FOOTER COMPACTO DE VERIFICACIÓN -->
    <footer id="contacto" class="verification-footer">
      <div class="footer-container">
        
        <div class="footer-top">
          <div class="brand-info">
            <span class="logo-main">MEGAPRINTER</span>
            <span class="logo-sub">Servicio Técnico & Equipamiento</span>
          </div>
          <div class="verif-tag">
            <span class="pulse-green"></span>
            Establecimiento Abierto
          </div>
        </div>

        <!-- TARJETA DE VERIFICACIÓN DE DATOS (RUC & LICENCIA) -->
        <div class="verif-card">
          <div class="verif-grid">
            
            <!-- DATOS RUC -->
            <div class="verif-item">
              <span class="verif-label">Razón Social / Titular</span>
              <span class="verif-val font-bold">Mendoza Marcillo Selena Mercedes</span>
            </div>
            
            <div class="verif-item">
              <span class="verif-label">Número de RUC</span>
              <span class="verif-val font-mono text-highlight">1314709419001</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Nombre Comercial</span>
              <span class="verif-val text-highlight">MEGAPRINTER</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Jurisdicción / Región</span>
              <span class="verif-val">Zona 8 / Guayas / Durán</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Estado Establecimiento</span>
              <span class="verif-val text-green">Abierto (Establecimiento N.º 2)</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Ubicación y Dirección</span>
              <span class="verif-val">Provincia Guayas, Cantón Guayaquil, Parroquia Tarqui (Barrio Orellana, Calle Tungurahua N.º 200 e Intersección Padre Solano)</span>
            </div>

            <!-- DATOS PERSONALES / LICENCIA -->
            <div class="verif-item">
              <span class="verif-label">Número de Licencia / Identificación</span>
              <span class="verif-val font-mono text-highlight">1314709419</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Nombres Completos</span>
              <span class="verif-val">Selena Mercedes Mendoza Marcillo</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Nacionalidad y Tipo Sangre</span>
              <span class="verif-val">Ecuador &bull; Tipo: O+</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Licencia / Categorías</span>
              <span class="verif-val">Categorías: A, B (Emisión: 06-07-2023 | Vencimiento: 04-07-2028)</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Fecha de Nacimiento</span>
              <span class="verif-val">25-10-1996</span>
            </div>

            <div class="verif-item">
              <span class="verif-label">Referencia Establecimiento</span>
              <span class="verif-val">Local Esquinero</span>
            </div>

            <div class="verif-item full-width">
              <span class="verif-label">Actividades Económicas Registradas</span>
              <p class="integrity-text">
                &bull; <strong>G46510101:</strong> Venta al por mayor de computadoras y equipo periférico.<br />
                &bull; <strong>G46591101:</strong> Venta al por mayor de maquinaria y equipo de oficina (calculadoras, máquinas de escribir, etc., excepto computadoras).<br />
                &bull; <strong>S95110101:</strong> Reparación y mantenimiento de computadoras de escritorio, portátiles, servidores, impresoras, pantallas, proyectores, escáneres y demás dispositivos informáticos.
              </p>
            </div>
            
            <div class="verif-item full-width">
              <span class="verif-label">Declaración de Autenticidad para Verificación de Negocio (Meta / SRI)</span>
              <p class="integrity-text">
                Este portal y dominio web oficial están asociados al Registro Único de Contribuyentes (RUC) N.º <strong>1314709419001</strong> registrado por <strong>Mendoza Marcillo Selena Mercedes</strong> bajo el nombre comercial <strong>MEGAPRINTER</strong>. La información fiscal expuesta aquí coincide estrictamente con los registros electrónicos oficiales vigentes emitidos por el Servicio de Rentas Internas (SRI) de la República del Ecuador, provista públicamente para fines exclusivos de verificación y validación de dominio del negocio.
              </p>
            </div>
          </div>
        </div>

      </div>

      <div class="footer-bottom">
        <p>&copy; 2026 MEGAPRINTER. Todos los derechos reservados.</p>
        <p>Guayaquil - Durán, Ecuador &bull; Hecho por <a href="https://github.com/MrKanx" target="_blank" rel="noopener noreferrer">Kankox</a></p>
      </div>
    </footer>
  </div>
</template>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800;900&family=Inter:wght@300;400;500;600;700&display=swap');

// Design Tokens - Cyber/High-Tech Luxury (MegaPrinter style)
$font-display: 'Outfit', sans-serif;
$font-body: 'Inter', sans-serif;

$color-bg-base: #0a0f1d;      // Deep cosmic dark blue/black
$color-bg-alt: #111827;       // Slate dark grey/blue
$color-surface: #1e293b;      // Slate surface
$color-border: rgba(56, 189, 248, 0.12); // Neon cian border accent
$color-text-main: #f8fafc;    // Off-white/slate light
$color-text-muted: #94a3b8;   // Slate muted grey
$color-accent-brass: #38bdf8; // Neon cian primary
$color-accent-brass-dark: #0284c7;
$color-accent-sage: #0f766e;  // Deep teal secondary
$color-accent-sage-light: #134e4a;

.megaprinter-wrapper {
  background-color: $color-bg-base;
  color: $color-text-main;
  font-family: $font-body;
  line-height: 1.6;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

// HEADER
.header {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
  padding: 1.5rem 3rem;
  box-sizing: border-box;

  .header-container {
    max-width: 1300px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .logo {
    display: flex;
    flex-direction: column;

    .logo-main {
      font-family: $font-display;
      font-weight: 800;
      font-size: 1.5rem;
      letter-spacing: 0.1em;
      color: #ffffff; // Keep it white against hero image background
    }

    .logo-sub {
      font-family: $font-display;
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      color: rgba(255, 255, 255, 0.7);
      margin-top: -0.1rem;
    }
  }

  .nav-cta {
    font-family: $font-display;
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #ffffff;
    text-decoration: none;
    border: 1px solid rgba(255, 255, 255, 0.3);
    padding: 0.6rem 1.25rem;
    border-radius: 4px;
    transition: all 0.3s ease;
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(5px);

    &:hover {
      background: #ffffff;
      color: $color-text-main;
      border-color: #ffffff;
    }
  }
}

// HERO
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 6rem 3rem 4rem;
  box-sizing: border-box;

  .hero-bg {
    position: absolute;
    inset: 0;
    background-size: cover;
    background-position: center;
    filter: brightness(0.65);
    z-index: 1;
    transform: scale(1.02);
    animation: panHero 20s infinite alternate ease-in-out;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(10, 10, 10, 0.85) 0%, rgba(10, 10, 10, 0.4) 60%, rgba(10, 10, 10, 0.6) 100%);
    z-index: 2;
  }

  .hero-content {
    position: relative;
    z-index: 10;
    max-width: 800px;
    margin: auto 0;

    .badge-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: rgba($color-accent-brass, 0.2);
      border: 1px solid rgba($color-accent-brass, 0.4);
      color: #ffffff;
      padding: 0.35rem 0.9rem;
      border-radius: 50px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      margin-bottom: 1.5rem;
      font-family: $font-display;

      .pulse-dot {
        width: 6px;
        height: 6px;
        background: $color-accent-brass;
        border-radius: 50%;
        box-shadow: 0 0 8px $color-accent-brass;
      }
    }

    .display-title {
      font-family: $font-display;
      font-size: clamp(2.5rem, 6.5vw, 4.8rem);
      font-weight: 900;
      line-height: 1.1;
      color: #ffffff;
      margin: 0 0 1.5rem;
      letter-spacing: -0.01em;

      .gradient-text {
        color: $color-accent-brass;
        font-weight: 300;
        font-style: italic;
      }
    }

    .hero-subtitle {
      font-size: clamp(1.1rem, 2vw, 1.35rem);
      color: rgba(255, 255, 255, 0.85);
      line-height: 1.6;
      margin-bottom: 2.5rem;
      max-width: 650px;
      font-weight: 300;
    }

    .hero-actions {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;

      .btn-primary {
        background: $color-accent-brass;
        color: #ffffff;
        font-family: $font-display;
        font-weight: 600;
        font-size: 0.85rem;
        text-transform: uppercase;
        letter-spacing: 0.08em;
        padding: 1rem 2rem;
        border-radius: 4px;
        text-decoration: none;
        transition: all 0.3s ease;
        box-shadow: 0 4px 15px rgba($color-accent-brass, 0.25);

        &:hover {
          background: #ffffff;
          color: $color-text-main;
          box-shadow: 0 4px 20px rgba(255, 255, 255, 0.3);
        }
      }

      .btn-secondary {
        border: 1px solid rgba(255, 255, 255, 0.4);
        color: #ffffff;
        font-family: $font-display;
        font-weight: 600;
        font-size: 0.85rem;
        text-transform: uppercase;
        letter-spacing: 0.08em;
        padding: 1rem 2rem;
        border-radius: 4px;
        text-decoration: none;
        transition: all 0.3s ease;
        background: rgba(255, 255, 255, 0.05);
        backdrop-filter: blur(5px);

        &:hover {
          background: rgba(255, 255, 255, 0.15);
          border-color: #ffffff;
        }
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
    color: rgba(255, 255, 255, 0.5);
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    margin-top: auto;
    font-family: $font-display;
    font-weight: 600;

    .mouse {
      width: 18px;
      height: 28px;
      border: 1px solid rgba(255, 255, 255, 0.4);
      border-radius: 10px;
      position: relative;

      &::after {
        content: '';
        position: absolute;
        top: 4px;
        left: 50%;
        transform: translateX(-50%);
        width: 2px;
        height: 4px;
        background: #ffffff;
        border-radius: 2px;
        animation: scrollWheel 2s infinite ease-in-out;
      }
    }
  }
}

// MARQUEE
.marquee-container {
  padding: 1.25rem 0;
  background: $color-bg-alt;
  border-top: 1px solid $color-border;
  border-bottom: 1px solid $color-border;
  overflow: hidden;
  white-space: nowrap;

  .marquee {
    display: inline-block;
    animation: marqueeMove 30s linear infinite;
    
    span {
      font-family: $font-display;
      font-weight: 600;
      font-size: 0.9rem;
      padding-right: 3rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: $color-text-muted;

      &::after {
        content: "•";
        margin-left: 3rem;
        color: $color-accent-brass;
      }
    }
  }
}

// GALLERY (NUESTRO TRABAJO)
.gallery {
  padding: 7rem 3rem;
  max-width: 1300px;
  margin: 0 auto;

  .gallery-header {
    margin-bottom: 4rem;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 2rem;
    flex-wrap: wrap;

    .section-tag {
      font-family: $font-display;
      font-size: 0.75rem;
      font-weight: 800;
      letter-spacing: 0.15em;
      color: $color-accent-brass;
      text-transform: uppercase;
      display: block;
      margin-bottom: 0.5rem;
    }

    .section-title {
      font-family: $font-display;
      font-size: clamp(2.2rem, 5vw, 3.5rem);
      font-weight: 900;
      margin: 0;
      letter-spacing: -0.01em;

      .gradient-text {
        font-weight: 300;
        font-style: italic;
        color: $color-accent-brass;
      }
    }

    .section-desc {
      max-width: 480px;
      font-size: 1rem;
      color: $color-text-muted;
      margin: 0;
      font-weight: 400;
    }
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 1.5rem;

    .gallery-item {
      position: relative;
      overflow: hidden;
      border-radius: 8px;
      border: 1px solid $color-border;
      background: $color-bg-alt;
      transition: all 0.4s ease;

      &.large {
        grid-column: span 7;
        aspect-ratio: 16 / 11;
      }
      
      &.wide {
        grid-column: span 12;
        aspect-ratio: 21 / 9;
      }

      &:not(.large):not(.wide) {
        grid-column: span 5;
        aspect-ratio: 16 / 11;
      }

      .image-wrapper {
        width: 100%;
        height: 100%;
        position: relative;

        img {
          width: 100%;
          height: 100%;
          object-fit: cover;
          transition: transform 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .item-overlay {
          position: absolute;
          inset: 0;
          background: linear-gradient(to top, rgba(20, 19, 18, 0.9) 0%, rgba(20, 19, 18, 0.2) 60%, rgba(20, 19, 18, 0.1) 100%);
          display: flex;
          flex-direction: column;
          justify-content: flex-end;
          padding: 2rem;
          color: #ffffff;
          transition: background 0.4s ease;

          .item-num {
            font-family: $font-display;
            font-size: 0.9rem;
            font-weight: 700;
            color: $color-accent-brass;
            margin-bottom: 0.25rem;
            letter-spacing: 0.05em;
          }

          h3 {
            font-family: $font-display;
            font-size: 1.5rem;
            font-weight: 700;
            margin: 0 0 0.4rem;
          }

          p {
            margin: 0;
            font-size: 0.88rem;
            color: rgba(255, 255, 255, 0.8);
            max-width: 90%;
            font-weight: 300;
          }
        }
      }

      &:hover {
        transform: translateY(-4px);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
        border-color: $color-accent-brass;

        .image-wrapper img {
          transform: scale(1.04);
        }
      }
    }
  }
}

// STORY SECTION
.story-section {
  background: $color-bg-alt;
  padding: 6rem 3rem;
  border-top: 1px solid $color-border;
  border-bottom: 1px solid $color-border;

  .story-container {
    max-width: 1100px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1.8fr;
    gap: 4rem;
    align-items: center;
  }

  .story-year {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    border-left: 2px solid $color-accent-brass;
    padding-left: 2rem;

    .year-num {
      font-family: $font-display;
      font-size: clamp(4rem, 8vw, 6.5rem);
      font-weight: 900;
      color: $color-accent-brass;
      line-height: 1;
    }

    .year-label {
      font-family: $font-display;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: $color-text-muted;
      margin-top: 0.5rem;
    }
  }

  .story-details {
    .section-tag {
      font-family: $font-display;
      font-size: 0.75rem;
      font-weight: 800;
      letter-spacing: 0.15em;
      color: $color-accent-brass;
      text-transform: uppercase;
      display: block;
      margin-bottom: 0.5rem;
    }

    .story-title {
      font-family: $font-display;
      font-size: clamp(2rem, 4vw, 2.8rem);
      font-weight: 800;
      margin: 0 0 1.5rem;
      letter-spacing: -0.01em;
    }

    .story-text {
      font-size: 1.05rem;
      color: $color-text-muted;
      line-height: 1.7;
      margin-bottom: 2rem;
      font-weight: 300;
    }

    .story-link {
      font-family: $font-display;
      font-size: 0.9rem;
      font-weight: 700;
      color: $color-text-main;
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      transition: color 0.3s;

      &:hover {
        color: $color-accent-brass;
      }
    }
  }
}

// HOW WE WORK (STEPS)
.steps-section {
  padding: 7rem 3rem;
  max-width: 1300px;
  margin: 0 auto;

  .steps-header {
    margin-bottom: 4rem;
    text-align: center;

    .section-tag {
      font-family: $font-display;
      font-size: 0.75rem;
      font-weight: 800;
      letter-spacing: 0.15em;
      color: $color-accent-brass;
      text-transform: uppercase;
      display: block;
      margin-bottom: 0.5rem;
    }

    .section-title {
      font-family: $font-display;
      font-size: clamp(2rem, 5vw, 3rem);
      font-weight: 800;
      margin: 0;
      letter-spacing: -0.01em;
    }
  }

  .steps-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;

    .step-card {
      background: $color-surface;
      border: 1px solid $color-border;
      border-radius: 6px;
      padding: 2.5rem;
      transition: all 0.3s ease;

      .step-num {
        font-family: $font-display;
        font-size: 2.2rem;
        font-weight: 300;
        color: $color-accent-brass;
        margin-bottom: 1.5rem;
        line-height: 1;
      }

      .step-title {
        font-family: $font-display;
        font-size: 1.25rem;
        font-weight: 700;
        margin: 0 0 0.75rem;
      }

      .step-desc {
        font-size: 0.88rem;
        color: $color-text-muted;
        margin: 0;
        line-height: 1.6;
        font-weight: 300;
      }

      &:hover {
        border-color: $color-accent-brass;
        transform: translateY(-4px);
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.04);
      }
    }
  }
}

// CALL TO ACTION
.cta-section {
  padding: 0 3rem 6rem;
  max-width: 1300px;
  margin: 0 auto;

  .cta-card {
    background: linear-gradient(135deg, $color-accent-sage 0%, darken($color-accent-sage, 15%) 100%);
    border-radius: 8px;
    padding: 5rem 3rem;
    text-align: center;
    color: #ffffff;
    box-shadow: 0 15px 35px rgba($color-accent-sage, 0.2);

    .cta-title {
      font-family: $font-display;
      font-size: clamp(2rem, 5vw, 3.2rem);
      font-weight: 800;
      margin: 0 0 1rem;
      letter-spacing: -0.01em;
    }

    .cta-subtitle {
      font-size: clamp(1rem, 2vw, 1.25rem);
      color: rgba(255, 255, 255, 0.85);
      margin: 0 0 2.5rem;
      font-weight: 300;
    }

    .cta-btn {
      display: inline-block;
      background: $color-accent-brass;
      color: #ffffff;
      font-family: $font-display;
      font-weight: 600;
      font-size: 0.88rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      padding: 1.1rem 2.5rem;
      border-radius: 4px;
      text-decoration: none;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba($color-accent-brass, 0.3);

      &:hover {
        background: #ffffff;
        color: $color-text-main;
        box-shadow: 0 4px 20px rgba(255, 255, 255, 0.4);
      }
    }
  }
}

// FOOTER DE VERIFICACIÓN COMPACTO
.verification-footer {
  background: #141312; // Rich slate charcoal
  color: #dbd9d4;
  padding: 3.5rem 3rem 2rem;
  border-top: 1px solid $color-border;

  .footer-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .footer-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    padding-bottom: 1.5rem;

    .brand-info {
      display: flex;
      flex-direction: column;

      .logo-main {
        font-family: $font-display;
        font-weight: 800;
        font-size: 1.5rem;
        letter-spacing: 0.08em;
        color: #ffffff;
      }

      .logo-sub {
        font-family: $font-display;
        font-size: 0.68rem;
        letter-spacing: 0.12em;
        color: $color-accent-brass;
        margin-top: -0.1rem;
      }
    }

    .verif-tag {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: rgba($color-accent-sage, 0.15);
      border: 1px solid rgba($color-accent-sage, 0.3);
      padding: 0.35rem 0.8rem;
      border-radius: 4px;
      font-size: 0.7rem;
      font-weight: 700;
      color: #9cbca2;
      text-transform: uppercase;
      letter-spacing: 0.05em;

      .pulse-green {
        width: 6px;
        height: 6px;
        background: #57b966;
        border-radius: 50%;
        box-shadow: 0 0 6px #57b966;
        animation: pulseGreen 2s infinite;
      }
    }
  }

  .verif-card {
    background: rgba(255, 255, 255, 0.015);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 6px;
    padding: 1.5rem;

    .verif-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.25rem;

      .verif-item {
        display: flex;
        flex-direction: column;
        gap: 0.25rem;

        &.full-width {
          grid-column: span 3;
          border-top: 1px solid rgba(255, 255, 255, 0.06);
          padding-top: 1rem;
          margin-top: 0.5rem;
        }

        .verif-label {
          font-family: $font-display;
          font-size: 0.68rem;
          color: rgba(255, 255, 255, 0.4);
          text-transform: uppercase;
          letter-spacing: 0.05em;
          font-weight: 700;
        }

        .verif-val {
          font-size: 0.9rem;
          color: #ffffff;

          &.font-bold {
            font-weight: 700;
          }

          &.text-green {
            color: #57b966;
            font-weight: 600;
          }
        }

        .integrity-text {
          font-size: 0.82rem;
          color: rgba(255, 255, 255, 0.65);
          margin: 0;
          line-height: 1.5;
        }
      }
    }
  }

  .footer-bottom {
    max-width: 1200px;
    margin: 2rem auto 0;
    padding-top: 1.25rem;
    border-top: 1px solid rgba(255, 255, 255, 0.04);
    display: flex;
    justify-content: space-between;
    font-size: 0.72rem;
    color: rgba(255, 255, 255, 0.3);

    p {
      margin: 0;
    }

    a {
      color: rgba(255, 255, 255, 0.5);
      text-decoration: none;
      transition: color 0.3s ease;
      
      &:hover {
        color: $color-accent-brass;
        text-decoration: underline;
      }
    }
  }
}

// UTILITIES & HELPER CLASSES
.font-mono {
  font-family: 'Courier New', Courier, monospace;
}

.text-highlight {
  color: $color-accent-brass !important;
  font-weight: 700;
}

// KEYFRAMES
@keyframes panHero {
  0% { transform: scale(1.02); }
  100% { transform: scale(1.06); }
}

@keyframes scrollWheel {
  0% { transform: translate(-50%, 0); opacity: 1; }
  100% { transform: translate(-50%, 12px); opacity: 0; }
}

@keyframes marqueeMove {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

@keyframes pulseGreen {
  0% { transform: scale(0.9); box-shadow: 0 0 0 0 rgba(87, 185, 102, 0.5); }
  70% { transform: scale(1); box-shadow: 0 0 0 5px rgba(87, 185, 102, 0); }
  100% { transform: scale(0.9); box-shadow: 0 0 0 0 rgba(87, 185, 102, 0); }
}

// RESPONSIVE DESIGN
@media (max-width: 1024px) {
  .header {
    padding: 1.5rem;
  }
  
  .hero {
    padding: 6rem 1.5rem 3rem;
  }

  .gallery {
    padding: 4rem 1.5rem;

    .gallery-grid {
      .gallery-item {
        &.large, &.wide, &:not(.large):not(.wide) {
          grid-column: span 12;
          aspect-ratio: 16 / 11;
        }
      }
    }
  }

  .story-section {
    padding: 4rem 1.5rem;
    
    .story-container {
      grid-template-columns: 1fr;
      gap: 2rem;
    }
  }

  .steps-section {
    padding: 4rem 1.5rem;

    .steps-grid {
      grid-template-columns: 1fr 1fr;
      gap: 1.25rem;
    }
  }

  .cta-section {
    padding: 0 1.5rem 4rem;
    
    .cta-card {
      padding: 4rem 2rem;
    }
  }

  .verification-footer {
    padding: 3rem 1.5rem 2rem;

    .footer-top {
      flex-direction: column;
      align-items: flex-start;
      gap: 1rem;
    }

    .verif-card .verif-grid {
      grid-template-columns: 1fr;
      
      .verif-item.full-width {
        grid-column: span 1;
      }
    }
    
    .footer-bottom {
      flex-direction: column;
      gap: 0.5rem;
    }
  }
}

@media (max-width: 600px) {
  .steps-section .steps-grid {
    grid-template-columns: 1fr;
  }
}
</style>
