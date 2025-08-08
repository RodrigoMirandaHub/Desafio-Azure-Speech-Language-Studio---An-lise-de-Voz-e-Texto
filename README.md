# Desafio Azure Speech & Language Studio - Análise de Voz e Texto

## Introdução

Neste projeto, explorei as ferramentas Azure Speech Studio e Language Studio para realizar análises de fala e linguagem natural em textos fornecidos. O objetivo foi aplicar conceitos teóricos em um ambiente prático, desenvolvendo habilidades para criação de soluções baseadas em inteligência artificial voltadas para voz e linguagem.

## Ferramentas Utilizadas

- **Azure Speech Studio**: Utilizado para síntese de voz (text-to-speech), reconhecimento de fala (speech-to-text) e análise emocional da fala.  
- **Azure Language Studio**: Aplicado para análise de sentimentos, classificação de texto e identificação de emoções em conteúdo textual.

## Metodologia

1. **Configuração do ambiente**  
   Criação dos recursos no Azure, incluindo a subscription e resource group necessários para executar os serviços de Speech e Language Studio.

2. **Processamento da fala**  
   Utilização do Speech Studio para transformar textos em áudio e vice-versa, além de aplicar análise emocional para identificar sentimentos na voz capturada.

3. **Análise de texto**  
   Aplicação do Language Studio para avaliar o sentimento (positivo, negativo, neutro), identificar emoções como alegria, tristeza, raiva, entre outras, e classificar textos conforme categorias pré-definidas.

4. **Interpretação dos resultados**  
   Coleta dos dados das análises e interpretação dos resultados para validar a eficiência dos modelos e detectar possíveis limitações.

## Resultados e Insights

- A análise de sentimento foi eficaz na maioria dos casos, especialmente para textos com carga emocional clara.  
- A análise emocional da fala trouxe uma camada adicional importante, permitindo identificar nuances que o texto isolado não mostraria.  
- Algumas limitações foram encontradas em textos neutros ou ambíguos, onde o modelo apresentou incertezas.  
- A integração entre Speech Studio e Language Studio potencializa aplicações em atendimento ao cliente, monitoramento de redes sociais e análise de feedback.
- -Acredito que as avaliações sao em momentos um pouco exageradas.

## Desafios Encontrados

- Inicialmente, dificuldade para configurar a subscription e resource group no Azure, superada com a criação da conta gratuita e familiarização com o portal.  
- Necessidade de adaptação do formato dos textos para melhor processamento pelos modelos.  
- Limitações na interpretação de emoções sutis ou contextos culturais específicos.

## Conclusão

A experiência proporcionou um entendimento prático sólido sobre o uso das ferramentas Azure para análise de voz e texto, destacando seu potencial para aplicações reais em IA conversacional e análise de sentimentos. Recomendo aprofundar a exploração das APIs para casos mais complexos e integrar com outras soluções de IA para maximizar resultados.

## Próximos Passos

- Implementar pipelines automáticos para análise em tempo real de áudios e textos.  
- Explorar customização dos modelos para domínios específicos.  
- Testar integração com chatbots para melhoria da experiência do usuário.

## Referências

- [Azure Speech Studio Documentation](https://learn.microsoft.com/azure/cognitive-services/speech-service/)  
- [Azure Language Studio Documentation](https://learn.microsoft.com/azure/cognitive-services/language-service/)  
- Microsoft Learn Labs: Speech & Language Studio
