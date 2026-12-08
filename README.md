# Nossa Bike (@nossabikerj): demo Próxima IA

Demo de site para a loja Nossa Bike (Rocha Miranda, RJ). Não indexável (noindex). Nenhuma mensagem enviada à loja.

## ATENÇÃO: exceção Pinterest (precisa validação do Douglas)
O fluxo obrigatório pede imagens de referência do Pinterest. Fiz as buscas logado na conta Próxima IA e **não achei imagens exatas** dos modelos:
- "AG MAX scooter elétrica 1000W"
- "Tank Geração 02 scooter elétrica"
- "e-town street plus 800w"

Por isso os ângulos dos veículos foram gerados no Google Flow **a partir dos flyers oficiais da própria loja** (posts do Instagram), usados como referência. A decisão de seguir assim foi do agente principal em 12/08 14:58 e **ainda será levada ao Douglas** junto com esta demo.

## Fontes (tudo da loja, nada inventado)
- Instagram https://www.instagram.com/nossabikerj/ (bio, logo, flyers, fotos de clientes)
- Endereço: Av. dos Italianos 633, Rocha Miranda, RJ. WhatsApp (21) 98399-4723.
- Bio: "Para todos os estilos de vida", "Em até 21x | Entregamos sem taxa RJ".
- Modelos: AG MAX, TANK Geração 02, STREET PLUS. Happy 500W ficou de fora (flyer parcial). Sem preços: "Valor sob consulta".
- Logo: vetorizado a partir da foto de perfil/post do Instagram.
- Fotos de clientes só na seção de clientes (posts 26 a 33 selecionados; posts 24 e 35 excluídos).

## Pesquisa 21st.dev
Referências de estrutura (nenhum código copiado; código próprio em HTML/CSS/JS):
- Hero dividido com card de mídia: https://21st.dev/@shadcnblockscom/components/hero-195-1 (Shadcnblocks.com; licença "unknown" na página)
- Lista consultada: https://21st.dev/community/components/s/hero (Ecommerce Hero, Hardware Hero, Split Hero With Image Cards)
- Seção de modelos: scroll fixo com veículo deslizando e troca frente/lado (método interno de site de produto em scroll).
- Pendência: o template da demo anterior não está registrado em nenhum README, então a diferença estrutural é afirmada só pela leitura visual, não por registro.

## Checklist
- [x] 4+ seções (hero, modelos, diferenciais, clientes, loja) e movimento desde o primeiro segundo
- [x] Veículos reais em movimento no scroll
- [x] Banner de cookies LGPD
- [x] Só "Demo feita pela Próxima IA" como marca de terceiros
- [x] Sem preços; sem pixels; noindex; OG tags
- [x] Responsivo 1280 e 390 sem overflow horizontal
- [ ] Cartão OG testado no WhatsApp real (antes de qualquer envio)
- [ ] Lighthouse/PageSpeed na URL publicada
