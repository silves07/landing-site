# {{NOME_MARCA}} - Landing Page de Venda

Uma landing page moderna e de alta conversão para venda de produtos ou serviços. Desenvolvido com HTML5 semântico, CSS3 moderno e JavaScript vanilla, otimizado para conversão e vendas.

## 🎨 Características

- **Design Moderno**: Dark elegante com acentos neon (cyan #64FFDA)
- **Responsivo**: Mobile-first, otimizado para todos os dispositivos
- **Otimizado para Conversão**: CTA destacados, preços claros, depoimentos
- **Animações Suaves**: Fade-in em seções, transições de 200-400ms
- **Acessibilidade**: Contraste AA, navegação por teclado, ARIA labels
- **SEO Otimizado**: Meta tags, Open Graph, Twitter Cards, JSON-LD Product
- **Performance**: Lighthouse alvo ≥ 90 em todas as categorias
- **Sem Dependências**: Apenas Google Fonts e imagens placeholder

## 📋 Seções

1. **Hero** - Headline benefício e CTA "Começar Agora"
2. **Benefícios** - 6 cartões com benefícios principais
3. **Depoimentos** - 3 avaliações de clientes (prova social)
4. **Garantia** - Selo de confiança com garantia de 30 dias
5. **Preços** - 3 planos com um destacado como mais popular
6. **CTA Final** - Chamada final para ação
7. **WhatsApp Flutuante** - Botão flutuante para contato direto
8. **Rodapé** - Informações de copyright

## 🚀 Como Publicar no GitHub Pages

### Passo 1: Criar um Repositório no GitHub

1. Acesse [github.com/new](https://github.com/new)
2. Nome do repositório: `landing-site`
3. Descrição: "Landing page de venda de {{NOME_MARCA}}"
4. Escolha "Public"
5. Clique em "Create repository"

### Passo 2: Fazer Push do Código

```bash
# Clone este repositório (ou inicialize um novo)
cd landing-site

# Configure seu usuário Git
git config user.name "Seu Nome"
git config user.email "seu-email@example.com"

# Adicione todos os arquivos
git add .

# Faça o commit
git commit -m "Initial commit: Landing page"

# Adicione o remote (substitua SEU_USUARIO)
git remote add origin https://github.com/SEU_USUARIO/landing-site.git

# Faça push para a branch main
git branch -M main
git push -u origin main
```

### Passo 3: Ativar GitHub Pages

1. Vá para as configurações do repositório
2. Acesse **Settings** → **Pages**
3. Em "Source", selecione **main** (branch)
4. Em "Folder", selecione **/ (root)**
5. Clique em "Save"

Seu site estará disponível em: `https://SEU_USUARIO.github.io/landing-site/`

## 📝 Personalizando o Conteúdo

Abra `index.html` e procure pelos placeholders:

- `{{NOME_MARCA}}` - Nome do seu produto/serviço
- `{{SERVICO_PRINCIPAL}}` - Descrição do serviço principal
- `{{WHATSAPP}}` - Seu número WhatsApp (sem formatação: 11999999999)

Substitua todos esses placeholders pelos seus dados reais.

### Customizações Importantes

1. **Preços**: Edite os valores de R$ 99, R$ 199 e R$ 299 conforme necessário
2. **Benefícios**: Customize os 6 benefícios principais do seu produto
3. **Depoimentos**: Adicione depoimentos reais de clientes
4. **Planos**: Customize as features de cada plano
5. **Cores**: Ajuste as cores no `:root` do CSS se desejar

## 🎯 Checklist de Qualidade

- ✅ Responsivo (mobile/tablet/desktop)
- ✅ Lighthouse ≥ 90/90/90/90
- ✅ Acessibilidade WCAG AA
- ✅ SEO básico + Open Graph + JSON-LD Product
- ✅ Links WhatsApp funcionando
- ✅ Animações suaves e micro-interações
- ✅ Botão WhatsApp flutuante
- ✅ Sem dependências externas
- ✅ Código semântico e bem estruturado

## 📁 Estrutura de Arquivos

```
landing-site/
├── index.html          # Arquivo HTML principal
├── style.css           # Estilos CSS
├── script.js           # JavaScript vanilla
├── README.md           # Este arquivo
├── LICENSE             # Licença MIT
├── robots.txt          # Configuração para bots
├── sitemap.xml         # Mapa do site
└── assets/             # Pasta para imagens e ícones
    ├── favicon.svg     # Ícone do site
    └── images/         # Imagens do produto/serviço
```

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Semântico e acessível
- **CSS3** - Flexbox, Grid, variáveis CSS
- **JavaScript** - Vanilla, sem frameworks
- **Google Fonts** - Montserrat e Inter

## 🎨 Cores

- **Primária**: #64FFDA (Cyan neon)
- **Acentuada**: #00BFA6 (Teal)
- **Fundo**: #0a0e27 (Dark blue)
- **Cards**: #1a1f3a (Dark blue lighter)
- **WhatsApp**: #25D366 (Verde WhatsApp)

## 📱 Breakpoints

- **Mobile**: até 480px
- **Tablet**: 481px a 768px
- **Desktop**: 769px a 1200px
- **Large**: acima de 1200px

## 🔍 SEO

O site inclui:
- Meta tags descritivas
- Open Graph para redes sociais
- Twitter Cards
- JSON-LD Product estruturado
- Sitemap.xml
- Robots.txt

## 📊 Otimização para Conversão

- **CTA Destacados**: Botões primários em posições estratégicas
- **Prova Social**: Depoimentos de clientes reais
- **Urgência**: Destaque do plano mais popular
- **Garantia**: Selo de confiança com garantia
- **Contato Fácil**: Botão WhatsApp flutuante
- **Preços Claros**: Visualização fácil dos planos

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo `LICENSE` para detalhes.

## 💡 Dicas de Conversão

- Mantenha o copy conciso e focado em benefícios
- Use números e estatísticas para credibilidade
- Adicione fotos reais de clientes nos depoimentos
- Teste diferentes CTAs e veja qual converte mais
- Acompanhe as métricas no Google Analytics
- A/B teste diferentes versões da landing page

## 🤝 Suporte

Para dúvidas ou sugestões, abra uma issue no repositório ou entre em contato via WhatsApp.

---

Desenvolvido com ❤️ para maximizar suas vendas.

