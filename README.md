# Fatiador

Ferramenta web para fatiar imagens numa grelha (retângulos ou células Voronoi) e tratar cada fatia com tramas gráficas: meio-tom, bitmap, limiar, linhas ou cor original. Tem movimento, reação ao som e projeção num segundo ecrã.

Inspirada no Slicer Studio de Toan Vu-Huu. Corre num único ficheiro `index.html`, sem dependências nem build.

## Funcionalidades

- **Fonte:** carregar, arrastar ou colar uma imagem; enquadramento, brilho e contraste.
- **Canvas:** 4:5, 1:1, 3:4, 2:3, 9:16, 16:9, 4:3, 3:2, A4 ou tamanho personalizado (até 4096 px por lado).
- **Cor:** papel e tinta (duotone) ou cores da própria imagem; cross process e saturação.
- **Fatias:** retângulos, Voronoi, Subdivisão, Tiras, Estilhaços ou Recortes (colagem com peças sobrepostas); colunas, linhas, irregularidade, desvanecer as bordas, trocar origens, sombra de papel, zoom, desalinhamento, rotação das fatias exteriores, espelhar e inverter por probabilidade, semente, grelha visível.
- **Tratamento:** Original, Meio-tom, Bitmap (Bayer), Limiar, Linhas, ou Misturar (cada fatia sorteia o seu).
- **Movimento:** deriva, balanço, pulsar do zoom, velocidade.
- **Som:** ficheiro de áudio ou microfone, analisado em graves, médios, agudos e nível. Cada banda pode mexer na deriva, balanço, pulsar, zoom, desalinhamento ou rotação. Há também uma opção para baralhar as fatias na batida.
- **Presets:** 15 do estúdio (cada clique sorteia uma variação), botão *Surpreende-me* para um look aleatório, mais os teus, guardados no browser, com exportação e importação em JSON.
- **Exportar:** PNG ao tamanho do canvas; vídeo WebM (6 s, ou até parares quando há som, com o áudio incluído).
- **Projeção:** botão *Projetar* abre uma janela só com a imagem; ou abre `index.html#projecao` noutra janela do mesmo browser, que segue o painel em tempo real.

## Atalhos

| Tecla | Ação |
|---|---|
| Espaço | Pausar / retomar |
| R | Baralhar (nova semente) |
| S | Surpreende-me (look aleatório) |
| Ctrl+Z / Ctrl+Shift+Z | Desfazer / refazer |

## Correr localmente

Abre `index.html` num browser, ou serve a pasta (necessário para a sincronização da projeção):

```
python3 -m http.server
```

## Publicar no GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root.
