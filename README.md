# 🚜 Simulador de Empilhadeira 3D (Three.js)

Um simulador de empilhadeira 3D interativo construído com Three.js, Tailwind CSS e Web Audio API, rodando diretamente no navegador em um único arquivo HTML.

## ✨ Funcionalidades

* Ambiente de Armazém 3D: Piso de concreto, faixas de segurança, estantes porta-paletes, cones, iluminação com sombras suaves e zona de entrega verde pulsante.
* Empilhadeira Detalhada: Contrapeso, grade de proteção (ROPS), volante, giroflex giratório, rodas traseiras direcionais e mastro telescópico com inclinação.
* Física de Caixas e Paletes: Gravidade, quique amortecido, empilhamento AABB, sistema de *sleep* (sem tremores), empurrão com atrito e deslizamento realista ao inclinar o mastro para frente.
* Áudio Sintetizado: Efeitos sonoros via Web Audio API (sem arquivos externos).
* Múltiplas Câmeras: 3ª Pessoa, Visão da Cabine e Visão Aérea.
* Controles Completos: Suporte a teclado e botões clicáveis/touch na tela.

## 🎮 Controles

| Tecla | Ação |
| :--- | :--- |
| `W` / `S` (ou `↑` / `↓`) | Acelerar / Ré |
| `A` / `D` (ou `←` / `→`) | Esterçar (direção traseira) |
| `Q` / `E` (ou `R` / `F`) | Subir / Descer garfos |
| `Z` / `X` | Inclinar mastro para trás / frente |
| `C` | Alternar câmera |
| `Espaço` | Freio de mão |

## 🚀 Como Executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/tarsislimadev/simulador-empilhadeira-3d.git
   ```
2. Abra o arquivo `index.html` diretamente no seu navegador (não requer servidor local).

## 🛠️ Tecnologias

* [Three.js](https://threejs.org/) (r128)
* [Tailwind CSS](https://tailwindcss.com/)
* Web Audio API
