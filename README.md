# <p align="center">Conta Litro</p>

<p align="center">
  <strong>Projeto Final - Disciplina de Mobile 2</strong><br>
  Engenharia de Software | Unicatólica-TO
</p>

---

## 📋 Sobre o Projeto

O **Conta Litro** é uma aplicação mobile desenvolvida em **Flutter** que auxilia motoristas no controle e previsão de gastos com combustível. A aplicação recebe dados inseridos pelo usuário (como distância percorrida, consumo médio do veículo e preço do combustível) e retorna uma análise detalhada do consumo esperado para o trajeto.

O app conta com telas de login e home, organizadas em cenas (scenes) com view e view model, além de um Design System próprio com componentes reutilizáveis (botões, campos de entrada, resultado e spinner).

## ✨ Funcionalidades

- **Cálculo de Consumo:** Estimativa de litros necessários para uma viagem.
- **Interface Intuitiva:** Design focado na experiência do usuário (UX) para entradas rápidas de dados.
- **Telas de login e home**, com repositório de autenticação.

## 🚀 Tecnologias Utilizadas

- **Linguagem:** Dart
- **Framework:** Flutter
- **Pacotes:** `http`, `lottie`, `lucide_icons`, `flutter_animate`
- **Boas Práticas:** Clean Code e padrão MVC

## 🛠️ Como Executar o Projeto

1. **Pré-requisitos:**
   - Flutter SDK instalado (o projeto usa Dart SDK `^3.7.2`).
   - Emulador Android/iOS ou dispositivo físico conectado.

2. **Clonar o repositório:**
   ```bash
   git clone https://github.com/joao-fcosta/conta-litro.git
   cd conta-litro
   ```

3. **Instalar dependências:**
   ```bash
   flutter pub get
   ```

4. **Executar a aplicação:**
   ```bash
   flutter run
   ```

## 📂 Estrutura

```text
conta-litro/
├── lib/
│   ├── app/
│   │   └── main.dart             # Ponto de entrada do app
│   ├── DesignSystem/             # Componentes reutilizáveis (botões, inputs, resultado, spinner)
│   ├── resources/                # Modelos, repositórios (ex.: autenticação) e constantes
│   └── scenes/                   # Telas: home e login (view, view model, service, factory)
├── android/
├── ios/
├── web/
├── windows/
└── pubspec.yaml
```

## 🔗 Projetos relacionados

- [conta-litro-ml-api](https://github.com/joao-fcosta/conta-litro-ml-api) — API de Machine Learning que prevê o consumo de combustível, projeto final da disciplina de Inteligência Artificial.

## 📄 Licença

Distribuído sob a [licença MIT](LICENSE).
