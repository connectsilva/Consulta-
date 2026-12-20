AGENDA SAÚDE PRO — PWA OFFLINE (v2.3)
=====================================

Conteúdo:
- index.html      → aplicativo completo (HTML + CSS + JavaScript)
- manifest.json   → configuração do PWA (nome, ícones, cores)
- sw.js           → Service Worker com cache offline (v4)
- icon-192.png    → ícone 192x192
- icon-512.png    → ícone 512x512 (também mascarável)

FUNCIONALIDADES LOCAIS
----------------------
- Compromissos de consulta, retorno, exame laboratorial, exame de imagem, vacina e outros.
- Favoritos com estrela, cores e ícones por categoria.
- Lista de preparos por consulta (jejum, documentos, exame anterior, chegada).
- Remédios com horários e controle da dose tomada no dia.
- Peso, pressão e glicose com gráfico local.
- Cadastro de vacinas, doses, local, data aplicada e próxima dose.
- Compartilhamento da consulta com WhatsApp fixo opcional.
- Impressão da agenda do mês.
- Backup JSON com compromissos, anexos, perfil, remédios, vacinas e medidas.
- Senha de 4 dígitos; biometria/Face ID quando o navegador e o aparelho suportarem.
- Tema escuro/claro e paletas de cores; nada é enviado para servidor.

COMO USAR
---------
1. Descompacte esta pasta em qualquer lugar.
2. O Service Worker só funciona em servidor local/HTTPS, não direto pelo
   arquivo (file://). Na pasta descompactada, rode:

      python3 -m http.server 8000

   Depois abra: http://localhost:8000

3. No celular ou computador, use a opção “Instalar aplicativo” /
   “Adicionar à tela de início” do navegador (Chrome, Edge ou Safari).

HOSPEDAGEM ESTÁTICA GRATUITA
-----------------------------
Suba os arquivos da pasta em GitHub Pages, Netlify Drop, Vercel ou
Cloudflare Pages; o index.html deve ficar na raiz. Depois de publicado
em HTTPS, o botão de instalar e o modo offline funcionam automaticamente.

DADOS
-----
Os dados ficam salvos no localStorage e no IndexedDB deste aparelho.
Use o menu ⚙️ → Dados → Exportar Backup antes de limpar o navegador
ou trocar de aparelho; depois use Importar Backup para restaurar.
