// 1. PALETA DE COLORES
$primary: #F28C38;           // Naranja Principal (Usado en botones, brillo)
$secondary: #24344B;         // Azul Secundario (Fondo de cards, Navbar)
$dark: #192738;              // Azul Muy Oscuro (Fondo principal, texto en cards claras)
$light: #D9D9D9;             // Gris Claro (Texto principal)
$tertiary: #F7B97E;          
$navbar-height: 180px; // cuando clico en barra navegación, el contenido se vea (no lo tapa navbar)
$body-color: #D9D9D9;

// 2. CONFIGURACIÓN DE TIPOGRAFÍA
$font-family-sans-serif: 'Poppins', sans-serif;
$font-size-base: 1.25rem;

$h1-font-size: 2.5rem;       
$h2-font-size: 1.5rem; 

// 3. VARIABLES DE TEMA DE BOOTSTRAP (Override)
// Sobrescribir el mapa de colores de tema de Bootstrap
$theme-colors: (
  "primary": $primary,
  "secondary": $secondary,
  "dark": $dark,
  "light": $light,
);

$grid-breakpoints: (
    xs: 0,
    sm: 576px,
    md: 984px,
    lg: 1000px,
    xl: 1200px
);

// Sobrescribir el fondo, color del cuerpo y border radius para Bootstrap
$body-bg: $dark;
$body-color: $light;
$body-bg: $dark;
$body-color-base: $body-color;
$border-radius: 2rem;

// 5. CSS3
// keyframes
@keyframes aparicion {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

// box-shadow
.btn-primary:hover {
    background-color: darken($primary, 10%) !important;
    box-shadow: $primary 0 0 15px !important;
    transition: 0.5s;
}
// rotate y scale
.foto-perfil:hover {
    rotate: 2deg;
    scale: 1.02;
    transition: 0.5s;
}
