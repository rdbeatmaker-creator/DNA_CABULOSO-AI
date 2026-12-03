# DNA_CABULOSO STUDIO 6.0 — projeto Android

Código-fonte, não APK. Não foi compilado nem testado em aparelho neste ambiente.

## Compilar
1. Instale Android Studio em um computador com JDK 17 e Android SDK 35.
2. Extraia o ZIP e abra a pasta dna_android no Android Studio.
3. Sincronize o Gradle (internet necessária para baixar AGP e Media3). Use Gradle 8.9 se solicitado. Não há wrapper incluído.
4. Build > Build APK(s). Instale o APK de depuração gerado no Xiaomi. Para distribuição, gere e assine uma versão release.

## Uso
Selecione vídeo local, escolha editar inteiro ou analisar áudio, marque os trechos desejados, configure logo e formato, e exporte. Mantenha o app aberto. O Media3 codifica H.264/AAC; o arquivo temporário é conferido por duração antes de publicar no MediaStore em Movies/DNA_CABULOSO. Não depende de FFmpeg web. A galeria pode demorar a indexar; o botão Abrir vídeo salvo usa a URI publicada.

## Limitações e testes pendentes
Análise é heurística de energia PCM, não reconhecimento neural de gols, placar ou narração. Não há captura ao vivo, login ou assinatura. Não há garantia de suporte a todos os codecs, vídeos longos ou exportação em segundo plano. A validação de duração não prova integridade visual ou sonora. Testar primeiro um vídeo de 60 s, depois múltiplos cortes e um vídeo longo; conferir duração, áudio, logo e presença na galeria. Use material autorizado. A compilação e as assinaturas das APIs Media3 ainda precisam ser verificadas em ambiente Android.

## Compilar pelo GitHub Actions
Extraia este ZIP e envie seu conteúdo (incluindo a pasta oculta .github) à raiz de um repositório. Se o navegador não enviar pastas ocultas, crie o arquivo .github/workflows/android.yml pelo botão Add file > Create new file e cole seu conteúdo. Na aba Actions, selecione Gerar APK Android > Run workflow. Após sucesso, abra a execução e baixe DNA-CABULOSO-APK em Artifacts. Extraia o APK do ZIP baixado. Este fluxo não foi executado neste ambiente.
