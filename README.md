<div align="center">

# 🌲 Projeto Final TNT – Labirinto 2D

**Jogo 2D top-down de sobrevivência em labirinto, feito em Unity 6 e C#**

![Unity](https://img.shields.io/badge/Unity_6-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![URP](https://img.shields.io/badge/URP_2D-222C37?style=for-the-badge&logo=unity&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-success?style=for-the-badge)

</div>

---

## 📝 Sobre o Projeto

Projeto final do curso de desenvolvimento de jogos 2D. O jogador explora um labirinto e precisa coletar os itens antes que a energia acabe. A energia cai com o tempo e, quanto menor ela fica, mais lento o personagem se move. Pelo caminho há inimigos com efeitos diferentes e power-ups.

## 🚀 Funcionalidades

### 🎯 Gameplay
- **Mapa embaralhado:** o labirinto é montado a partir de pedaços colocados em ordem aleatória numa grade 2×2, então cada partida tem um layout diferente (`MapShuffler`).
- **Energia e vidas:** a energia cai a cada segundo e reduz a velocidade aos poucos. Quando zera, o jogador perde uma vida (`PlayerSurvivalSystem`).
- **Itens que mudam de lugar:** a cada 30 s os itens coletáveis vão para outro ponto do mapa, sempre longe das paredes (`SpawnerLabirinto`).
- **Contador de passos** do jogador (`StepTracker`).

### 👾 Inimigos
| Script | Efeito |
|---|---|
| `EnemyAI` | Movimentação dos inimigos |
| `EnemyDamage` | Causa dano ao jogador |
| `EnemyFreezer` | Congela o jogador por 5 s |
| `EnemySlow` | Deixa o jogador mais lento |
| `EnemyConfuse` | Confunde o jogador |

### ⚡ Power-ups
- 🛡️ **Escudo** (`PowerUpShield`)
- 💨 **Velocidade** (`PowerUpSpeed`)
- 🔋 **Energia** (`ItemEnergia`)

### 🗺️ Cenas e Interface
- Menu principal com seleção de mapa: **Floresta** e **Futurista**
- Pausa com a tecla **P**
- HUD com barra de energia, vidas e avisos de status
- Iluminação ambiente dinâmica e trilha sonora

---

## 🛠️ Tecnologias

- **Engine:** Unity 6 (6000.3) – Universal Render Pipeline 2D
- **Linguagem:** C#
- **Pacotes:** Input System · Cinemachine · Tilemap

## ▶️ Como Rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/YrtZone/2D-Game-final.git
   ```
2. Abra a pasta pelo **Unity Hub** (Unity 6000.3 ou mais recente).
3. Abra a cena `Assets/Scenes/MENU.unity` e aperte **Play**.

---

## 👨‍💻 Autor

Desenvolvido por **Denilson Araujo**: [@YrtZone](https://github.com/YrtZone)
