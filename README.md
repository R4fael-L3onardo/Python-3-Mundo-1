# 🐍 Python 3 · Mundo 1

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Curso](https://img.shields.io/badge/Curso%20em%20Vídeo-Mundo%201-FFD43B)
![Status](https://img.shields.io/badge/status-concluído-2EA44F)

Meus primeiros passos em Python: exercícios, desafios e anotações do **Mundo 1** do curso de Python 3 do [Curso em Vídeo](https://www.cursoemvideo.com), com o professor Gustavo Guanabara.

## 📚 O que pratiquei

| Exercícios | Assunto | Exemplo |
|---|---|---|
| 001 a 004 | Primeiros comandos e tipos primitivos | Analisar o que foi digitado |
| 005 a 015 | Operadores aritméticos | Conversor de moeda, tabuada, aluguel de carro |
| 016 a 021 | Uso de módulos | Sorteio de alunos, tocar um MP3 |
| 022 a 027 | Manipulação de textos | Analisar um nome ou uma frase |
| 028 a 035 | Condições (`if` / `else`) | Jogo de adivinhação, ano bissexto, triângulos |

## 🗂️ Estrutura

| Pasta | Conteúdo |
|---|---|
| [`Exercícios/`](Exerc%C3%ADcios) | Os 35 exercícios, cada um com o enunciado no topo do arquivo |
| [`Desafios/`](Desafios) | 3 desafios do começo do curso |
| [`Testes/`](Testes) | Experimentos feitos durante as aulas |
| [`Print Aulas/`](Print%20Aulas) | Capturas de tela usadas como material de consulta |

## ▶️ Como executar

É preciso ter o [Python 3](https://www.python.org/downloads/) instalado.

```bash
git clone https://github.com/R4fael-L3onardo/Python-3-Mundo-1.git
cd Python-3-Mundo-1/Exercícios
python ex028.py
```

O exercício 021 também precisa do Pygame:

```bash
pip install pygame
```

## 💡 Um exemplo

O exercício 030 diz se um número é par ou ímpar:

```python
numero = int(input("Me diga um número qualquer: "))

if numero % 2:
    print("O número {} é ÍMPAR.".format(numero))
else:
    print("O número {} é PAR.".format(numero))
```

## 🎓 Certificado

Curso de 40 horas concluído em 5 de outubro de 2020: [ver certificado](Python-3-Mundo-1-40-Horas-Certificado-Curso-em-Video.pdf).

---

Feito por **Rafael Leonardo** · [@R4fael-L3onardo](https://github.com/R4fael-L3onardo)
