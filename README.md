<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/3/3e/Android_logo_2019.png" width="100" alt="Android Logo"/>

# 🔗 App_SuaURL — Android

**Aplicativo Android nativo que demonstra o uso de _Intents Implícitas_ para abrir URLs no navegador padrão do sistema.**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.java.com/)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Android Studio](https://img.shields.io/badge/Android%20Studio-20232A?style=for-the-badge&logo=androidstudio&logoColor=3DDC84)](https://developer.android.com/studio)
[![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Finalizado-25D366?style=for-the-badge)]()

</div>

---

> ![Estudo](https://img.shields.io/badge/📚-Projeto%20de%20Estudo-8957e5?style=for-the-badge)
>
> Feito no curso de desenvolvimento Android da DIO para praticar a abertura de URLs com Intents. Não é um produto em produção: o objetivo é registrar o aprendizado.

---

## 📌 Sobre o Projeto

O **App_SuaURL** é um aplicativo Android nativo desenvolvido em Java com o objetivo de exemplificar o uso de **Intents Implícitas** para abrir links em navegadores externos (por exemplo, Chrome, Firefox). O projeto mostra como capturar uma URL fornecida pelo usuário, validar e disparar uma Intent para redirecionar o usuário ao navegador padrão do dispositivo.

> 🎯 Foco em educação: ideal para quem está começando a entender comunicação entre apps e Intents Implícitas.

---

## ✨ Funcionalidades

| Recurso | Descrição |
|---|---|
| 🌐 **Abertura de URLs** | Abre links no navegador padrão usando Intents Implícitas |
| 🔍 **Validação básica** | Verifica se a URL inserida tem formato mínimo antes de abrir |
| ↪️ **Compatibilidade** | Funciona com qualquer navegador instalado que aceite Intents de visualização |
| 🧩 **Exemplo didático** | Código simples e comentado para aprendizado rápido |

---

## 🛠️ Tecnologias & Ferramentas

<div align="center">

| Tecnologia | Detalhe |
|---|---|
| ☕ Java | Linguagem principal |
| 🤖 Android SDK | Plataforma alvo |
| 🛠️ Android Studio | IDE de desenvolvimento |
| 🔧 Gradle (Kotlin DSL) | Sistema de build |
| 🐙 Git / GitHub | Versionamento e hospedagem |
</div>

---

## 🚀 Como Executar

### Pré-requisitos

- ✅ Android Studio (versão recomendada atual)  
- ✅ SDK do Android configurado  
- ✅ Emulador ou dispositivo Android com conexão à internet

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/RDEsley/App_SuaURL.git

# 2. Acesse a pasta do projeto
cd App_SuaURL
```

Abra o **Android Studio** → `File > Open` → selecione a pasta do projeto. Aguarde o **Gradle Sync** finalizar. Selecione um emulador ou dispositivo e clique em **Run ▶**.

---

## 📂 Estrutura do Projeto

```
App_SuaURL/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/         # Código-fonte Java (com.suaurl...)
│   │   │   ├── res/          # layouts, drawables, values
│   │   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── build.gradle.kts
└── settings.gradle.kts
```

---

---

## 📚 Aprendizados

- Como construir e disparar **Intents Implícitas** para ação `ACTION_VIEW`.  
- Validação simples de URLs antes de enviar a Intent.  
- Boas práticas para tratar exceções quando nenhum app puder responder à Intent.  
- Organização mínima de projeto Android em Java.

---

## 🪪 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

<a href="https://github.com/RDEsley"><img src="https://github.com/RDEsley.png?size=200" width="100" alt="Richard Oliveira"></a>

**Richard Oliveira**<br>
Full Stack Developer · Fundador da [Fate Eight Tech](https://fateeight.com.br)

[GitHub](https://github.com/RDEsley) · [LinkedIn](https://linkedin.com/in/richardesley) · [Portfólio](https://richardesley.dev)

<sub>Feito em Brasília, DF</sub>

</div>
