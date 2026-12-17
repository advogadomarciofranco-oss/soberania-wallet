# Soberania Wallet Lab — 0.1.0

Projeto Android nativo **de laboratório**, em Kotlin, para telefones ARM64 (alvo: Poco X8 Pro). Não é uma carteira de dinheiro real: não cria chaves, não recebe depósitos e não assina/envia operações. Sem permissões de rede no APK Lab. Não é auditado.

## Nesta etapa

- Interface original, em português, adaptável à tela do Android, com PAXG na Base, Bitcoin e redes planejadas.
- Motor de política Free Only com valores **inteiramente fictícios** e bloqueio em caso de custos incompletos, patrocínio insuficiente, rota/protocolo não verificados ou destino público.
- Dependência oficial Hinkal Android SDK 0.1.3. A tela Redes contém uma única chamada de metadados local, `Mobile.supportedChainsJSON()`. Não há implementação de HostWallet, conexão, prova, transmissão nem confirmação de compatibilidade de PAXG.
- Tests unitários e workflow CI para gerar APK debug ARM64/x86_64 no GitHub Actions.
- UI sem logins, sem carteira pré-criada, sem seeds, sem dados reais ou endereços fictícios que possam receber fundos.

## Gerar o APK (GitHub Actions)

1. Crie um repositório **privado** seu no GitHub. Extraia o ZIP e envie todo o conteúdo da pasta SoberaniaWallet, incluindo a pasta oculta `.github`, para a raiz do repositório na branch `main`. (O ZIP não tem Gradle wrapper; o CI instala Gradle 8.11.1.)
2. Abra Actions > Build Android lab > Run workflow (se a execução não iniciar automaticamente).
3. Após o CI passar nos testes, na execução concluída baixe o artifact `SoberaniaWallet-Lab-0.1.0`. Extraia o APK e o arquivo SHA256SUMS.txt.
4. Verifique a integridade do APK e instale apenas esse APK compilado por você. Se necessário, autorize temporariamente a origem instaladora no HyperOS/Android e revogue a permissão após a instalação.
5. A assinatura debug é apenas para laboratório. Não importe dados de produção. Não envie valores à interface.

**Importante:** o build não foi executado no ambiente de desenvolvimento atual, que não possui Android SDK, Gradle ou JDK completo. O workflow é o caminho proposto para compilar e detectar incompatibilidades. Não existe APK compilado neste pacote. O dispositivo não foi testado.

## Compilar localmente (opcional)

JDK 17, Gradle 8.11.1, Android SDK plataforma 35 e build-tools 35.0.0. Defina ANDROID_HOME para o SDK.

```sh
gradle --no-daemon :app:testDebugUnitTest :app:assembleDebug
```

## Estado das integrações

| Função | Estado |
|---|---|
| Hinkal SDK | Dependência declarada; consulta de metadados prevista, ainda não compilada |
| PAXG na Base | Rede suportada pelo emissor; shield e liquidez não validados |
| Gas abstraction | Planejada; necessita relayer/patrocínio |
| Auto-shield | Planejado; não operacional |
| Free Only | Simulador local de política; não valida cotações assinadas reais |
| Cross-chain payment | Simulador; nenhuma rota real |
| Bitcoin nativo / Silent Payments / Payjoin / Lightning | Planejados, não implementados |
| Segurança de produção | Pendente de modelo de ameaças, revisão, auditoria externa e testes de recuperação |

## Critérios para próxima fase

1. Confirmar contrato PAXG oficial e suporte do token na implantação Hinkal Base, condições de liquidez, termos e custos.
2. Validar licença e disponibilidade de todos os componentes externos, comportamento do SDK, metadados enviados, chaves e recuperação.
3. Implementar signer Android local com armazenamento protegido pelo Keystore, recuperação testada e proteção de operações. Nunca transmitir segredos a servidores.
4. Integrar exclusivamente testnet; bloquear mainnet por padrão.
5. Recebimento protegido apenas em compatibilidade comprovada; nunca apresentar endereço público como privado. Proteger também contra associação de metadados.
6. Validar cotações autenticadas, taxas em cada ativo, prazo de validade, slippage, proteção do destinatário e patrocínio real. A simulação atual NÃO serve como política de autorização de produção.
7. Integrar módulos BTC auditados (BIP-352 e Payjoin; Lightning se suportado), sem alegar anonimato absoluto.
8. Revisar dependências, builds reproduzíveis, auditoria independente, testes em ARM64 e recuperação de carteira antes de habilitar mainnet.

## Fontes oficiais

- Hinkal Android SDK: https://hinkal.io/docs/hinkal-mobile-sdk-android-android-sdk
- Instalação / ABIs: https://hinkal.io/docs/hinkal-mobile-sdk-android-installation
- Contratos e circuitos: https://github.com/Hinkal-Protocol/Hinkal-Contracts-Circuits
- Taxas Hinkal: https://hinkal.io/docs/hinkal-app-fees
- PAXG Base: https://www.paxos.com/blog/paxg-launches-on-base-bringing-regulated-gold-to-borrowers-on-coinbase
- BIP-352: https://github.com/bitcoin/bips/blob/master/bip-0352.mediawiki
- Payjoin: https://bitcoinops.org/en/topics/payjoin/
- Android AGP 8.9: https://developer.android.com/build/releases/agp-8-9-0-release-notes

O código original deste aplicativo é disponibilizado sob MIT. As dependências e documentação externa mantêm as próprias licenças; não há cópia dos contratos ou da interface proprietária da Hinkal.
