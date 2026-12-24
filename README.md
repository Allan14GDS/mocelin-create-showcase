# Mocelin Create — Vitrine Digital & Plataforma Institucional

![TanStack Start](https://img.shields.io/badge/TanStack_Start-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

> **Projeto em produção:** [mocelin.co](https://mocelin.co)  
> **Desenvolvido na:** Mocelin Create  
> **Atuação:** Desenvolvedor Full Stack & Infraestrutura

![Capa Mocelin Create](./assets/cover.jpg)

---

## Sobre o Projeto

A **Mocelin Create** é uma boutique de comunicação e marketing digital com atuação na América do Sul e Europa. O projeto consistiu no desenvolvimento da vitrine digital trilíngue da agência (**EN / PT / IT**), reunindo apresentação institucional, portfólio curado de cases, páginas de ofertas (*Consulting*, *Academy*, *Studio*, *Talent*), blog e áreas autenticadas para clientes e equipe.

---

## Minha Atuação & Decisões Técnicas

- **Pré-renderização Estática (SSG) com Fallback SSR:** Construído com **TanStack Start**, **TanStack Router** (rotas baseadas em arquivos), **React 19** e **Vite 8** na **Vercel**. Um plugin próprio de pré-renderização gera as páginas estáticas no build — eliminando invocações serverless quando todas renderizam com sucesso e mantendo SSR automático como fallback.
- **Internacionalização (i18n) Leve & Própria:** Suporte trilíngue (**Inglês, Português e Italiano**) sem dependência de bibliotecas externas, com persistência da preferência do usuário no navegador.
- **Portais Autenticados & Banco de Dados:** Integração com **Supabase** (Auth + PostgreSQL com **Row Level Security**) para separação de acesso entre o portal do cliente (`/portal/client`) e o portal da equipe (`/portal/team`), além do gerenciamento de candidaturas de talentos com validação em banco e proteção *honeypot*.
- **Performance & Animações Nativas:** Estilização com **Tailwind CSS v4** (tokens em CSS variables) e animações de entrada, *marquee*, *float* e *parallax* implementadas diretamente com CSS e `IntersectionObserver`, sem peso adicional de bibliotecas de motion.
- **Portfólio & SEO Técnico:** Integração de cases com mídia servida via CDN do **Behance**, *lazy loading* de imagens, cache imutável de assets e metadados/Open Graph configurados por rota.

---

## Galeria

### Portfólio & Cases Selecionados
![Portfólio Mocelin Create](./assets/portfolio.jpg)

### Quem Somos (*Crea & Differenzia*)
![Quem Somos Mocelin Create](./assets/quem-somos.jpg)

### Estúdio de Produção Audiovisual
![Studio Mocelin Create](./assets/studio.jpg)

---

## Propriedade Intelectual

Este repositório tem caráter exclusivamente documental e de portfólio (*Showcase / Case Study*). O código-fonte, identidade visual e ativos da **Mocelin Create** são privados e de propriedade intelectual da **Mocelin Create**.
