# M.web
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>L'Atelier Capillaire — Salon de coiffure haut de gamme Paris 8e</title>
    <meta name="description" content="Salon de coiffure intimiste et haut de gamme à Paris 8e. Spécialiste balayage sur-mesure, coupes stylisées et soins capillaires d'exception.">
    
    <!-- Open Graph (Partage Réseaux Sociaux) -->
    <meta property="og:title" content="L'Atelier Capillaire — Salon de coiffure haut de gamme">
    <meta property="og:description" content="Un atelier intimiste où coupe, couleur et soin se pensent sur-mesure à Paris 8e.">
    <meta property="og:image" content="https://images.unsplash.com/photo-1562322140-8baeececf3df?auto=format&fit=crop&w=1200&q=80">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,400;9..144,500;9..144,600&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root{
            --blanc-casse:#FAF7F2;
            --blanc-pur:#FFFFFF;
            --beige-nude:#EAE0CF;
            --beige-nude-deep:#DBC7A7;
            --or-brosse:#AD8A55;
            --or-clair:#C9A876;
            --or-pale:#E4D2AC;
            --brun-profond:#372C22;
            --brun-doux:#75695A;
            --ligne:#E3D8C4;
            --ombre: 0 20px 50px -25px rgba(55,44,34,0.35);
        }

        *{margin:0;padding:0;box-sizing:border-box;}
        html{scroll-behavior:smooth;}

        body{
            background:var(--blanc-casse);
            color:var(--brun-profond);
            font-family:'Manrope', sans-serif;
            font-weight:400;
            line-height:1.6;
            overflow-x:hidden;
        }

        h1,h2,h3,h4,.serif{
            font-family:'Fraunces', serif;
            font-weight:500;
            letter-spacing:-0.01em;
            color:var(--brun-profond);
        }

        .eyebrow{
            font-family:'Manrope', sans-serif;
            font-size:0.72rem;
            letter-spacing:0.22em;
            text-transform:uppercase;
            color:var(--or-brosse);
            font-weight:700;
            display:inline-flex;
            align-items:center;
            gap:10px;
        }

        .eyebrow::before{
            content:"";
            width:26px;
            height:1px;
            background:var(--or-brosse);
            display:inline-block;
        }

        a{color:inherit;text-decoration:none;}
        img{max-width:100%;display:block;}
        section{position:relative;}

        .wrap{
            max-width:1180px;
            margin:0 auto;
            padding:0 32px;
        }

        /* ---------- Boutons ---------- */
        .btn{
            display:inline-flex;
            align-items:center;
            justify-content:center;
            gap:10px;
            padding:16px 30px;
            font-family:'Manrope', sans-serif;
            font-weight:700;
            font-size:0.85rem;
            letter-spacing:0.04em;
            text-transform:uppercase;
            border-radius:2px;
            cursor:pointer;
            border:1px solid transparent;
            transition:transform .35s cubic-bezier(.2,.8,.2,1), box-shadow .35s ease, background .35s ease, color .35s ease;
            white-space:nowrap;
        }

        .btn-gold{
            background:var(--or-brosse);
            color:var(--blanc-casse);
            box-shadow:0 12px 24px -12px rgba(173,138,85,0.65);
        }

        .btn-gold:hover{
            transform:translateY(-2px);
            box-shadow:0 18px 30px -12px rgba(173,138,85,0.75);
        }

        .btn-outline{
            background:transparent;
            color:var(--brun-profond);
            border:1px solid var(--brun-profond);
        }

        .btn-outline:hover{
            background:var(--brun-profond);
            color:var(--blanc-casse);
        }

        .btn-outline-light{
            background:transparent;
            color:var(--blanc-casse);
            border:1px solid rgba(250,247,242,0.55);
        }

        .btn-outline-light:hover{
            background:var(--blanc-casse);
            color:var(--brun-profond);
        }

        .btn svg{width:16px;height:16px;flex-shrink:0;}

        /* ---------- Navigation ---------- */
        header.nav{
            position:fixed;
            top:0;left:0;right:0;
            z-index:100;
            background:rgba(250,247,242,0.86);
            backdrop-filter:blur(14px);
            border-bottom:1px solid var(--ligne);
            transition:background .4s ease;
        }

        .nav-inner{
            max-width:1180px;
            margin:0 auto;
            padding:18px 32px;
            display:flex;
            align-items:center;
            justify-content:space-between;
        }

        .logo{
            font-family:'Fraunces', serif;
            font-size:1.25rem;
            letter-spacing:0.02em;
        }

        .logo em{font-style:italic;color:var(--or-brosse);}

        .nav-links{
            display:flex;
            gap:34px;
            font-size:0.82rem;
            letter-spacing:0.06em;
            text-transform:uppercase;
            font-weight:600;
        }

        .nav-links a{
            position:relative;
            padding-bottom:4px;
        }

        .nav-links a::after{
            content:"";
            position:absolute;
            left:0;bottom:0;
            width:0%;
            height:1px;
            background:var(--or-brosse);
            transition:width .35s ease;
        }

        .nav-links a:hover::after{width:100%;}

        .nav-right{display:flex;align-items:center;gap:22px;}

        .nav-tel{
            display:flex;
            flex-direction:column;
            text-align:right;
            font-size:0.78rem;
            line-height:1.3;
        }

        .nav-tel span{color:var(--brun-doux);}
        .nav-tel strong{font-family:'Fraunces',serif;font-size:1rem;font-weight:500;}

        .burger{display:none;background:none;border:none;cursor:pointer;}

        /* ---------- Hero ---------- */
        .hero{
            min-height:100vh;
            display:flex;
            align-items:center;
            padding-top:110px;
            background: radial-gradient(ellipse at 85% 15%, rgba(201,168,118,0.28), transparent 55%), linear-gradient(180deg, var(--blanc-casse) 0%, var(--beige-nude) 100%);
            overflow:hidden;
        }

        .hero-grid{
            display:grid;
            grid-template-columns:1.05fr 0.95fr;
            gap:60px;
            align-items:center;
        }

        .hero-text h1{
            font-size:clamp(2.6rem, 5.2vw, 4.4rem);
            line-height:1.04;
            margin:22px 0 26px;
        }

        .hero-text h1 .accent{
            font-style:italic;
            color:var(--or-brosse);
        }

        .hero-text p{
            max-width:440px;
            color:var(--brun-doux);
            font-size:1.05rem;
            margin-bottom:38px;
        }

        .hero-ctas{display:flex;gap:16px;flex-wrap:wrap;margin-bottom:46px;}

        .hero-meta{
            display:flex;
            gap:40px;
            padding-top:28px;
            border-top:1px solid var(--ligne);
            max-width:460px;
        }

        .hero-meta div strong{
            display:block;
            font-family:'Fraunces',serif;
            font-size:1.5rem;
            font-weight:500;
        }

        .hero-meta div span{
            font-size:0.75rem;
            text-transform:uppercase;
            letter-spacing:0.08em;
            color:var(--brun-doux);
        }

        .hero-visual{position:relative;}

        .hero-frame{
            position:relative;
            border-radius:4px;
            overflow:hidden;
            aspect-ratio:4/5;
            box-shadow:var(--ombre);
            background:linear-gradient(160deg, var(--beige-nude-deep), var(--or-pale));
        }

        .hero-frame img{
            width:100%;height:100%;object-fit:cover;
            filter:saturate(1.02);
        }

        .hero-frame::after{
            content:"";
            position:absolute;inset:0;
            box-shadow:inset 0 0 0 1px rgba(255,255,255,0.25);
        }

        .hero-badge{
            position:absolute;
            bottom:-28px;left:-28px;
            background:var(--blanc-pur);
            padding:20px 24px;
            box-shadow:var(--ombre);
            display:flex;
            align-items:center;
            gap:14px;
            max-width:230px;
        }

        .hero-badge svg{width:30px;height:30px;color:var(--or-brosse);flex-shrink:0;}
        .hero-badge p{font-size:0.78rem;color:var(--brun-doux);line-height:1.35;}
        .hero-badge strong{display:block;font-family:'Fraunces',serif;font-size:0.95rem;color:var(--brun-profond);font-weight:500;}

        /* Signature : ligne mèche dorée */
        .strand{
            position:absolute;
            pointer-events:none;
            z-index:1;
        }

        .strand-hero{top:6%;left:42%;width:340px;height:600px;opacity:0.55;}

        .strand path{
            stroke:var(--or-brosse);
            stroke-width:1.4;
            fill:none;
            stroke-linecap:round;
            stroke-dasharray:900;
            stroke-dashoffset:900;
            animation:draw 2.6s ease-out .3s forwards;
        }

        @keyframes draw{to{stroke-dashoffset:0;}}

        .divider-wave{
            display:block;
            width:100%;
            height:60px;
        }

        .divider-wave path{
            stroke:var(--or-clair);
            stroke-width:1.2;
            fill:none;
            opacity:0.7;
        }

        /* ---------- Section header générique ---------- */
        .section-head{
            max-width:620px;
            margin-bottom:64px;
        }

        .section-head h2{
            font-size:clamp(2rem, 3.4vw, 2.9rem);
            margin-top:16px;
            line-height:1.12;
        }

        .section-head p{
            color:var(--brun-doux);
            margin-top:18px;
            font-size:1.02rem;
            max-width:540px;
        }

        .section-head.center{margin-left:auto;margin-right:auto;text-align:center;}
        .section-head.center .eyebrow::before, .section-head.center .eyebrow{justify-content:center;}
        .section-head.center p{margin-left:auto;margin-right:auto;}

        section.pad{padding:120px 0;}

        /* ---------- Services ---------- */
        .services{background:var(--blanc-pur);}

        .services-grid{
            display:grid;
            grid-template-columns:repeat(3, 1fr);
            gap:2px;
            background:var(--ligne);
            border:1px solid var(--ligne);
        }

        .service-card{
            background:var(--blanc-pur);
            padding:52px 40px;
            display:flex;
            flex-direction:column;
            transition:background .4s ease;
        }

        .service-card:hover{background:var(--blanc-casse);}

        .service-icon{
            width:52px;height:52px;
            color:var(--or-brosse);
            margin-bottom:30px;
        }

        .service-card h3{
            font-size:1.5rem;
            font-weight:500;
            margin-bottom:10px;
        }

        .service-meta{
            font-size:0.75rem;
            text-transform:uppercase;
            letter-spacing:0.08em;
            color:var(--or-brosse);
            font-weight:700;
            margin-bottom:18px;
        }

        .service-card p{
            color:var(--brun-doux);
            font-size:0.95rem;
            flex-grow:1;
            margin-bottom:26px;
        }

        .service-link{
            font-size:0.8rem;
            text-transform:uppercase;
            letter-spacing:0.06em;
            font-weight:700;
            display:inline-flex;
            align-items:center;
            gap:8px;
            color:var(--brun-profond);
            border-top:1px solid var(--ligne);
            padding-top:18px;
        }

        .service-link svg{width:14px;height:14px;transition:transform .3s ease;}
        .service-card:hover .service-link svg{transform:translateX(5px);}

        /* ---------- À propos ---------- */
        .about{
            background:var(--beige-nude);
        }

        .about-grid{
            display:grid;
            grid-template-columns:0.85fr 1.15fr;
            gap:70px;
            align-items:center;
        }

        .about-photo{
            position:relative;
        }

        .about-photo .frame{
            aspect-ratio:3/4;
            overflow:hidden;
            box-shadow:var(--ombre);
            background:linear-gradient(160deg, var(--beige-nude-deep), var(--or-pale));
        }

        .about-photo img{width:100%;height:100%;object-fit:cover;}

        .about-signature{
            position:absolute;
            bottom:24px;right:-24px;
            background:var(--brun-profond);
            color:var(--blanc-casse);
            padding:22px 26px;
            max-width:210px;
            font-family:'Fraunces',serif;
            font-style:italic;
            font-size:0.95rem;
            line-height:1.5;
            box-shadow:var(--ombre);
        }

        .about-content .eyebrow{margin-bottom:18px;}

        .about-content h2{
            font-size:clamp(1.9rem,3vw,2.6rem);
            margin-bottom:22px;
            line-height:1.16;
        }

        .about-content p{
            color:var(--brun-doux);
            margin-bottom:18px;
            max-width:520px;
        }

        .about-quote{
            font-family:'Fraunces',serif;
            font-style:italic;
            font-size:1.2rem;
            color:var(--brun-profond);
            border-left:2px solid var(--or-brosse);
            padding-left:22px;
            margin:30px 0;
            max-width:460px;
        }

        .about-tags{
            display:flex;
            flex-wrap:wrap;
            gap:12px;
            margin-top:28px;
        }

        .about-tags span{
            font-size:0.75rem;
            letter-spacing:0.05em;
            text-transform:uppercase;
            font-weight:700;
            border:1px solid var(--or-brosse);
            color:var(--or-brosse);
            padding:9px 16px;
        }

        /* ---------- Galerie ---------- */
        .gallery{background:var(--blanc-casse);}

        .gallery-grid{
            display:grid;
            grid-template-columns:repeat(3, 1fr);
            gap:28px;
        }

        .compare{
            position:relative;
            aspect-ratio:3/4;
            overflow:hidden;
            cursor:ew-resize;
            box-shadow:var(--ombre);
            background:var(--beige-nude);
        }

        .compare img{
            position:absolute;inset:0;
            width:100%;height:100%;
            object-fit:cover;
            user-select:none;
            pointer-events:none;
        }

        .compare .after{filter:saturate(1.08) contrast(1.02);}
        .compare .before{
            clip-path:inset(0 50% 0 0);
            transition:clip-path .05s linear;
        }

        .compare-handle{
            position:absolute;
            top:0;bottom:0;
            left:50%;
            width:2px;
            background:var(--blanc-pur);
            transform:translateX(-1px);
            pointer-events:none;
        }

        .compare-handle::after{
            content:"";
            position:absolute;
            top:50%;left:50%;
            width:42px;height:42px;
            border-radius:50%;
            background:var(--blanc-pur);
            transform:translate(-50%,-50%);
            box-shadow:0 8px 20px rgba(55,44,34,0.3);
            background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23AD8A55' stroke-width='1.8'%3E%3Cpath d='M8 5l-5 7 5 7M16 5l5 7-5 7'/%3E%3C/svg%3E");
            background-repeat:no-repeat;
            background-position:center;
            background-size:20px;
        }

        .compare-tags{
            position:absolute;
            top:14px;left:14px;right:14px;
            display:flex;
            justify-style:space-between;
            font-size:0.68rem;
            letter-spacing:0.1em;
            text-transform:uppercase;
            font-weight:700;
            z-index:3;
            pointer-events:none;
        }

        .compare-tags span{
            background:rgba(250,247,242,0.9);
            color:var(--brun-profond);
            padding:6px 10px;
        }

        .compare-caption{
            margin-top:16px;
            display:flex;
            justify-content:space-between;
            align-items:baseline;
        }

        .compare-caption h4{font-family:'Fraunces',serif;font-weight:500;font-size:1.05rem;}
        .compare-caption span{font-size:0.75rem;color:var(--brun-doux);text-transform:uppercase;letter-spacing:0.05em;}

        .gallery-hint{
            text-align:center;
            font-size:0.8rem;
            color:var(--brun-doux);
            margin-top:44px;
            font-style:italic;
            font-family:'Fraunces',serif;
        }

        /* ---------- Contact ---------- */
        .contact{
            background:var(--brun-profond);
            color:var(--blanc-casse);
        }

        .contact .eyebrow{color:var(--or-clair);}
        .contact .eyebrow::before{background:var(--or-clair);}

        .contact-grid{
            display:grid;
            grid-template-columns:0.9fr 1.1fr;
            gap:70px;
        }

        .contact-info h2{
            color:var(--blanc-casse);
            font-size:clamp(1.9rem,3vw,2.6rem);
            margin:16px 0 24px;
            line-height:1.15;
        }

        .contact-info > p{
            color:rgba(250,247,242,0.68);
            max-width:420px;
            margin-bottom:38px;
        }

        .info-row{
            display:flex;
            gap:18px;
            padding:20px 0;
            border-top:1px solid rgba(250,247,242,0.14);
        }

        .info-row:last-of-type{border-bottom:1px solid rgba(250,247,242,0.14);}

        .info-row svg{width:20px;height:20px;color:var(--or-clair);flex-shrink:0;margin-top:2px;}
        .info-row strong{display:block;font-family:'Fraunces',serif;font-weight:500;font-size:1rem;margin-bottom:4px;}
        .info-row span{font-size:0.88rem;color:rgba(250,247,242,0.65);line-height:1.5;}

        .contact-info .hero-ctas{margin-top:34px;margin-bottom:0;}

        .contact-form{
            background:var(--blanc-casse);
            color:var(--brun-profond);
            padding:48px;
            box-shadow:var(--ombre);
        }

        .contact-form h3{font-size:1.3rem;margin-bottom:6px;}
        .contact-form > p{color:var(--brun-doux);font-size:0.88rem;margin-bottom:30px;}

        .form-row{display:grid;grid-template-columns:1fr 1fr;gap:18px;}

        .field{margin-bottom:20px;}

        .field label{
            display:block;
            font-size:0.72rem;
            text-transform:uppercase;
            letter-spacing:0.07em;
            font-weight:700;
            color:var(--brun-doux);
            margin-bottom:8px;
        }

        .field input,.field select,.field textarea{
            width:100%;
            border:none;
            border-bottom:1px solid var(--ligne);
            background:transparent;
            padding:10px 2px;
            font-family:'Manrope',sans-serif;
            font-size:0.95rem;
            color:var(--brun-profond);
            transition:border-color .3s ease;
        }

        .field input:focus,.field select:focus,.field textarea:focus{
            outline:none;
            border-color:var(--or-brosse);
        }

        .field textarea{resize:vertical;min-height:80px;}

        .contact-form .btn{width:100%;margin-top:8px;}

        .form-note{
            font-size:0.72rem;
            color:var(--brun-doux);
            margin-top:14px;
            text-align:center;
        }

        /* ---------- Footer ---------- */
        footer{
            background:var(--brun-profond);
            color:rgba(250,247,242,0.6);
            border-top:1px solid rgba(250,247,242,0.12);
            padding:44px 0;
        }

        .footer-inner{
            display:flex;
            justify-content:space-between;
            align-items:center;
            flex-wrap:wrap;
            gap:20px;
        }

        .footer-inner .logo{color:var(--blanc-casse);font-size:1.1rem;}

        .footer-links{display:flex;gap:26px;font-size:0.82rem;}
        .footer-links a:hover{color:var(--or-clair);}

        .footer-note{font-size:0.75rem;}

        /* ---------- Bouton flottant mobile ---------- */
        .floating-call{
            position:fixed;
            bottom:22px;right:22px;
            z-index:200;
            display:none;
            align-items:center;
            gap:10px;
            background:var(--or-brosse);
            color:var(--blanc-casse);
            padding:15px 22px;
            border-radius:40px;
            box-shadow:0 14px 30px -10px rgba(173,138,85,0.7);
            font-weight:700;
            font-size:0.85rem;
        }

        .floating-call svg{width:16px;height:16px;}

        /* ---------- Reveal on scroll ---------- */
        .reveal{
            opacity:0;
            transform:translateY(28px);
            transition:opacity .8s ease, transform .8s ease;
        }

        .reveal.in{opacity:1;transform:translateY(0);}

        @media (prefers-reduced-motion: reduce){
            html{scroll-behavior:auto;}
            .reveal{opacity:1;transform:none;transition:none;}
            .strand path{animation:none;stroke-dashoffset:0;}
        }

        /* ---------- Responsive ---------- */
        @media (max-width: 980px){
            .hero-grid,.about-grid,.contact-grid{grid-template-columns:1fr;}
            .hero-visual{order:-1;max-width:420px;margin:0 auto;}
            .services-grid{grid-template-columns:1fr;}
            .gallery-grid{grid-template-columns:repeat(2,1fr);}
            .about-signature{right:0;}
            
            /* Responsive Nav Links */
            .nav-links{
                display:none;
                position:absolute;
                top:100%; left:0; right:0;
                background:var(--blanc-casse);
                flex-direction:column;
                padding:24px 32px;
                border-bottom:1px solid var(--ligne);
                box-shadow:var(--ombre);
                gap:20px;
            }
            .nav-links.active{
                display:flex;
            }
            
            .nav-tel{display:none;}
            .burger{display:block;}
            .floating-call{display:flex;}
            .form-row{grid-template-columns:1fr;}
        }

        @media (max-width: 600px){
            .wrap{padding:0 22px;}
            section.pad{padding:80px 0;}
            .gallery-grid{grid-template-columns:1fr;}
            .hero-badge{position:static;margin-top:20px;max-width:none;}
            .contact-form{padding:32px 26px;}
        }
    </style>
</head>
<body>

    <!-- ===== NAVIGATION ===== -->
    <header class="nav">
        <div class="nav-inner">
            <a href="#" class="logo">L'Atelier <em>Capillaire</em></a>
            <nav class="nav-links">
                <a href="#services">Prestations</a>
                <a href="#about">La fondatrice</a>
                <a href="#galerie">Réalisations</a>
                <a href="#contact">Contact</a>
            </nav>
            <div class="nav-right">
                <div class="nav-tel">
                    <span>Prendre RDV</span>
                    <strong>01 84 27 56 90</strong>
                </div>
                <a href="tel:+33184275690" class="btn btn-gold">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                    Appeler pour RDV
                </a>
                <button class="burger" aria-label="Menu">
                    <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 6h18M3 12h18M3 18h18"/></svg>
                </button>
            </div>
        </div>
    </header>

    <!-- ===== HERO ===== -->
    <section class="hero">
        <svg class="strand strand-hero" viewBox="0 0 340 600" xmlns="http://www.w3.org/2000/svg">
            <path d="M20 0 C 120 60, -20 160, 90 230 S 260 340, 140 430 S 40 520, 180 600" />
        </svg>

        <div class="wrap hero-grid">
            <div class="hero-text">
                <span class="eyebrow">Salon haut de gamme — Paris 8e</span>
                <h1>Révélez votre<br><span class="accent">beauté naturelle</span></h1>
                <p>Un atelier intimiste où coupe, couleur et soin se pensent sur-mesure, pour une beauté qui vous ressemble — jamais imposée, toujours révélée.</p>
                <div class="hero-ctas">
                    <a href="tel:+33184275690" class="btn btn-gold">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                        Appeler pour RDV
                    </a>
                    <a href="#contact" class="btn btn-outline">Réserver en ligne</a>
                </div>
                <div class="hero-meta">
                    <div><strong>18 ans</strong><span>D'expertise capillaire</span></div>
                    <div><strong>4.9/5</strong><span>Avis clientes</span></div>
                    <div><strong>100%</strong><span>Colorations soin</span></div>
                </div>
            </div>

            <div class="hero-visual">
                <div class="hero-frame">
                    <!-- IMAGE HERO RESTAURÉE / HAUTE QUALITÉ -->
                    <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?auto=format&fit=crop&w=1000&q=80" alt="Cliente au balayage lumineux et naturel dans un salon élégant" loading="eager">
                </div>
                <div class="hero-badge">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 2l2.4 6.6L21 11l-6.6 2.4L12 20l-2.4-6.6L3 11l6.6-2.4z"/></svg>
                    <p><strong>Diagnostic offert</strong>à chaque première visite</p>
                </div>
            </div>
        </div>
    </section>

    <svg class="divider-wave" viewBox="0 0 1180 60" preserveAspectRatio="none">
        <path d="M0 30 C 200 0, 300 60, 500 30 S 800 0, 1000 30 S 1100 55, 1180 30" />
    </svg>

    <!-- ===== SERVICES ===== -->
    <section class="services pad" id="services">
        <div class="wrap">
            <div class="section-head reveal">
                <span class="eyebrow">Nos prestations</span>
                <h2>Trois savoir-faire,<br>une seule exigence</h2>
                <p>Chaque prestation est précédée d'un diagnostic personnalisé pour composer un résultat fidèle à la nature de votre cheveu.</p>
            </div>
        </div>
        <div class="wrap">
            <div class="services-grid">
                <div class="service-card reveal">
                    <svg class="service-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="6" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M20 4L8.12 15.88M14.47 14.48L20 20M8.12 8.12L12 12"/></svg>
                    <div class="service-meta">45 — 75 min · dès 68€</div>
                    <h3>Coupe Stylisée</h3>
                    <p>Une coupe architecturée autour de votre visage et de votre texture, pensée pour se coiffer naturellement au quotidien.</p>
                    <span class="service-link">Découvrir <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg></span>
                </div>

                <div class="service-card reveal">
                    <svg class="service-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v4M12 21v-4M4.2 6.2l2.8 2.8M17 15l2.8 2.8M3 12h4M17 12h4M4.2 17.8L7 15M17 9l2.8-2.8"/><circle cx="12" cy="12" r="3"/></svg>
                    <div class="service-meta">2h30 — 3h30 · dès 145€</div>
                    <h3>Balayage Signature</h3>
                    <p>Un dégradé de lumière peint main, mèche par mèche, pour un effet soleil authentique qui grandit avec vos racines.</p>
                    <span class="service-link">Découvrir <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg></span>
                </div>

                <div class="service-card reveal">
                    <svg class="service-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2c3 4 6 7.5 6 11.5A6 6 0 1 1 6 13.5C6 9.5 9 6 12 2z"/></svg>
                    <div class="service-meta">40 min · dès 42€</div>
                    <h3>Soins Profonds</h3>
                    <p>Un protocole nourrissant sur-mesure, à la vapeur, pour restaurer la fibre capillaire et sublimer la brillance naturelle.</p>
                    <span class="service-link">Découvrir <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg></span>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== À PROPOS ===== -->
    <section class="about pad" id="about">
        <div class="wrap about-grid">
            <div class="about-photo reveal">
                <div class="frame">
                    <!-- PORTRAIT FONDATRICE MODERNE & ÉLÉGANT -->
                    <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=800&q=80" alt="Portrait de Camille Fontaine, fondatrice de L'Atelier Capillaire">
                </div>
                <div class="about-signature">« Chaque chevelure raconte une histoire. La mienne est de l'écouter. »</div>
            </div>

            <div class="about-content reveal">
                <span class="eyebrow">La fondatrice</span>
                <h2>Camille Fontaine, une vision du geste juste</h2>
                <p>Formée aux techniques de coloration parisienne puis affinée dix ans durant auprès des plus grandes maisons, Camille fonde L'Atelier Capillaire en 2014 avec une conviction simple : la vraie beauté ne se copie pas, elle se révèle.</p>
                <p>Son approche allie précision technique et écoute attentive, pour des transformations qui respectent avant tout la santé du cheveu et la personnalité de chaque cliente.</p>
                <p class="about-quote">« Mon métier n'est pas de transformer, mais de révéler ce qui est déjà là. »</p>
                <div class="about-tags">
                    <span>Coloriste certifiée</span>
                    <span>Spécialiste balayage</span>
                    <span>18 ans d'expérience</span>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== GALERIE AVANT / APRÈS ===== -->
    <section class="gallery pad" id="galerie">
        <div class="wrap">
            <div class="section-head center reveal" style="margin-left:auto;margin-right:auto;">
                <span class="eyebrow">Réalisations</span>
                <h2>Avant / Après</h2>
                <p>Faites glisser pour révéler la transformation.</p>
            </div>

            <div class="gallery-grid">
                
                <!-- 1. Balayage Miel -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1519699047748-de8e457a634e?auto=format&fit=crop&w=700&q=80" alt="Après — balayage miel lumineux">
                        <img class="before" src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?auto=format&fit=crop&w=700&q=80" alt="Avant — cheveux plats sans relief">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Balayage miel</h4><span>Signature</span></div>
                </div>

                <!-- 2. Carré structuré -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=700&q=80" alt="Après — carré structuré dynamique">
                        <img class="before" src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=700&q=80" alt="Avant — longueurs abîmées">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Carré structuré</h4><span>Coupe stylisée</span></div>
                </div>

                <!-- 3. Fibre restaurée (Soin) -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1527799820374-dcf8d9d4a388?auto=format&fit=crop&w=700&q=80" alt="Après — fibre capillaire soyeuse et nourrie">
                        <img class="before" src="https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=700&q=80" alt="Avant — cheveu sec et cassant">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Fibre restaurée</h4><span>Soin profond</span></div>
                </div>

                <!-- 4. Cuivre automnal -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1605497788044-5a32c7078486?auto=format&fit=crop&w=700&q=80" alt="Après — coloration cuivre chaleureuse">
                        <img class="before" src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=700&q=80" alt="Avant — couleur terne">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Cuivre automnal</h4><span>Balayage signature</span></div>
                </div>

                <!-- 5. Dégradé long -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1492106087820-71f1a00d2b11?auto=format&fit=crop&w=700&q=80" alt="Après — dégradé fluide avec du mouvement">
                        <img class="before" src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=700&q=80" alt="Avant — cheveux raides massifs">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Dégradé long</h4><span>Coupe stylisée</span></div>
                </div>

                <!-- 6. Brillance vapeur -->
                <div class="reveal">
                    <div class="compare" data-compare>
                        <div class="compare-tags"><span>Avant</span><span>Après</span></div>
                        <img class="after" src="https://images.unsplash.com/photo-1487412947147-5cebf100ffc2?auto=format&fit=crop&w=700&q=80" alt="Après — brillance miroir intense">
                        <img class="before" src="https://images.unsplash.com/photo-1508214751196-bcfd4ca60f91?auto=format&fit=crop&w=700&q=80" alt="Avant — cheveu déshydraté">
                        <div class="compare-handle"></div>
                    </div>
                    <div class="compare-caption"><h4>Brillance vapeur</h4><span>Soin profond</span></div>
                </div>

            </div>
            <p class="gallery-hint">Chaque transformation est unique — comme chaque chevelure.</p>
        </div>
    </section>

    <!-- ===== CONTACT ===== -->
    <section class="contact pad" id="contact">
        <div class="wrap contact-grid">
            <div class="contact-info reveal">
                <span class="eyebrow">Nous rencontrer</span>
                <h2>Prenons rendez-vous</h2>
                <p>Sur simple appel ou via le formulaire, notre équipe vous recontacte sous 24h pour composer le rendez-vous qui vous correspond.</p>

                <div class="info-row">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
                    <div><strong>Adresse</strong><span>14 rue de la Beauté, 75008 Paris</span></div>
                </div>

                <div class="info-row">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg>
                    <div><strong>Horaires</strong><span>Mardi – Samedi · 9h30 – 19h00</span></div>
                </div>

                <div class="info-row">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                    <div><strong>Téléphone</strong><span>01 84 27 56 90</span></div>
                </div>

                <div class="hero-ctas">
                    <a href="tel:+33184275690" class="btn btn-gold">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                        Appeler pour RDV
                    </a>
                    <a href="https://maps.google.com" target="_blank" class="btn btn-outline-light">Voir sur la carte</a>
                </div>
            </div>

            <!-- FORMULAIRE AVEC RACCORDEMENT WEB3FORMS (Mettre ta clé API à la place de VOTRE_CLE_API) -->
            <form class="contact-form reveal" id="contact-form" action="https://api.web3forms.com/submit" method="POST">
                <input type="hidden" name="access_key" value="VOTRE_CLE_API">
                <h3 class="serif">Formulaire de contact</h3>
                <p>Décrivez votre besoin, nous vous rappelons rapidement.</p>

                <div class="form-row">
                    <div class="field">
                        <label for="nom">Nom</label>
                        <input id="nom" name="nom" type="text" placeholder="Votre nom" required>
                    </div>
                    <div class="field">
                        <label for="tel">Téléphone</label>
                        <input id="tel" name="telephone" type="tel" placeholder="06 00 00 00 00" required>
                    </div>
                </div>

                <div class="field">
                    <label for="prestation">Prestation souhaitée</label>
                    <select id="prestation" name="prestation">
                        <option>Coupe Stylisée</option>
                        <option>Balayage Signature</option>
                        <option>Soins Profonds</option>
                        <option>Je ne sais pas encore</option>
                    </select>
                </div>

                <div class="field">
                    <label for="message">Message</label>
                    <textarea id="message" name="message" placeholder="Précisez vos disponibilités ou votre demande..."></textarea>
                </div>

                <button type="submit" class="btn btn-gold">Envoyer ma demande</button>
                <p class="form-note">Réponse sous 24h ouvrées · Aucune donnée transmise à des tiers</p>
            </form>
        </div>
    </section>

    <!-- ===== FOOTER ===== -->
    <footer>
        <div class="wrap footer-inner">
            <a href="#" class="logo">L'Atelier <em style="color:var(--or-clair);font-style:italic;">Capillaire</em></a>
            <div class="footer-links">
                <a href="#services">Prestations</a>
                <a href="#about">La fondatrice</a>
                <a href="#galerie">Réalisations</a>
                <a href="#contact">Contact</a>
            </div>
            <div class="footer-note">© 2026 L'Atelier Capillaire — 14 rue de la Beauté, 75008 Paris</div>
        </div>
    </footer>

    <!-- ===== BOUTON FLOTTANT MOBILE ===== -->
    <a href="tel:+33184275690" class="floating-call">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
        Appeler
    </a>

    <!-- ===== SCRIPTS ===== -->
    <script>
        // Menu Burger Mobile
        const burger = document.querySelector('.burger');
        const navLinks = document.querySelector('.nav-links');

        burger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Fermer le menu burger quand on clique sur un lien
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // Reveal on scroll
        const revealEls = document.querySelectorAll('.reveal');
        const io = new IntersectionObserver((entries) => {
            entries.forEach(e => {
                if(e.isIntersecting){
                    e.target.classList.add('in');
                    io.unobserve(e.target);
                }
            });
        }, { threshold: 0.15 });

        revealEls.forEach(el => io.observe(el));

        // Nav background on scroll
        const navEl = document.querySelector('header.nav');
        window.addEventListener('scroll', () => {
            navEl.style.boxShadow = window.scrollY > 20 ? '0 1px 0 rgba(55,44,34,0.06)' : 'none';
        });

        // Avant / Après slider
        document.querySelectorAll('[data-compare]').forEach(box => {
            const before = box.querySelector('.before');
            const handle = box.querySelector('.compare-handle');
            let active = false;

            function setPos(clientX){
                const rect = box.getBoundingClientRect();
                let pct = ((clientX - rect.left) / rect.width) * 100;
                pct = Math.max(0, Math.min(100, pct));
                before.style.clipPath = `inset(0 ${100 - pct}% 0 0)`;
                handle.style.left = pct + '%';
            }

            box.addEventListener('pointerdown', (e) => {
                active = true;
                setPos(e.clientX);
            });

            window.addEventListener('pointermove', (e) => {
                if(active) setPos(e.clientX);
            });

            window.addEventListener('pointerup', () => active = false);
            box.addEventListener('mouseleave', () => active = false);

            // Auto démonstration légère au premier affichage
            let demo = 20;
            let dir = 1;
            const obs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if(entry.isIntersecting){
                        const interval = setInterval(() => {
                            demo += dir * 1.2;
                            if(demo >= 55){ dir = -1; }
                            if(demo <= 20){ clearInterval(interval); }
                            setPos(box.getBoundingClientRect().left + (box.getBoundingClientRect().width * demo / 100));
                        }, 16);
                        setTimeout(() => clearInterval(interval), 1400);
                        obs.unobserve(box);
                    }
                });
            }, { threshold: 0.4 });

            obs.observe(box);
        });

        // Formulaire
        document.getElementById('contact-form').addEventListener('submit', function(e){
            const btn = this.querySelector('button[type="submit"]');
            btn.textContent = 'Envoi en cours...';
            btn.style.opacity = '0.75';
        });
    </script>
</body>
</html>
