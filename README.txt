AGENDA SAÚDE PRO — PWA (versão offline / instalável)
=====================================================

Conteúdo:
- index.html      → aplicativo completo (HTML + CSS + JavaScript)
- manifest.json   → configuração do PWA (nome, ícones, cores)
- sw.js           → Service Worker (cache offline)
- icon-192.png    → ícone 192x192
- icon-512.png    → ícone 512x512 (também mascarável)

COMO USAR
---------
1. Descompacte esta pasta em qualquer lugar.
2. O Service Worker só funciona em servidor local/HTTPS, não direto pelo
   arquivo (file://). Na pasta descompactada, rode:

      python3 -m http.server 8000

   Depois abra: http://localhost:8000

3. No celular ou computador, use a opção "Instalar aplicativo" /
   "Adicionar à tela de início" do navegador (Chrome/Edge/Safari).

OPÇÕES DE HOSPEDAGEM GRATUITAS
------------------------------
- GitHub Pages, Netlify Drop, Vercel Cloudflare Pages ou Firebase Hosting:
  basta subir os arquivos da pasta (o index.html deve ficar na raiz).
- Depois de publicado em HTTPS, o botão de instalar e o modo offline
  funcionam automaticamente.

DADOS
-----
Os compromissos ficam salvos no localStorage do navegador (por aparelho).
Use o menu ⚙️ para exportar/importar backup em JSON.
