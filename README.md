# flutter-vehicle-maintenance-ai

App Flutter que utiliza a **API da Anthropic (Claude)** para recomendar manutenções preventivas e corretivas em veículos com base no histórico do usuário, quilometragem, modelo e padrões de uso.

## Objetivo

Demonstrar integração de LLM (Claude) em um aplicativo mobile real, com prompts bem desenhados, controle de custo de tokens, segurança da chave de API e UX adequada para conversas técnicas com o usuário.

## Funcionalidades planejadas

- Cadastro do(s) veículo(s) (modelo, ano, motorização, quilometragem)
- Registro do histórico de manutenções já realizadas
- Recomendações personalizadas geradas pela Claude (peças, prazos, sintomas)
- Chat livre para perguntas técnicas sobre o veículo
- Lembretes locais para próximas revisões
- Histórico das conversas armazenado localmente

## Stack

- **Flutter** 3.x / Dart 3.x
- **Anthropic Claude API** (`claude-3-5-sonnet` ou `claude-3-haiku`)
- **dio** — cliente HTTP
- **flutter_dotenv** — leitura segura de variáveis de ambiente
- **isar** ou **drift** — banco local
- **flutter_riverpod** — gerência de estado
- **flutter_local_notifications** — lembretes de revisão

## Arquitetura

```
lib/
├── core/
│   ├── ai/              # claude_client, prompt_builder, token_counter
│   └── config/          # env_loader
├── data/
│   ├── local/           # vehicle_dao, maintenance_dao
│   └── repositories/
├── domain/
│   ├── entities/        # vehicle, maintenance, recommendation
│   └── usecases/        # ask_recommendation, log_maintenance
└── presentation/
    └── pages/
```

## Segurança

> **Nunca commitar a chave da API no repositório.**

A `ANTHROPIC_API_KEY` é carregada de um arquivo `.env` (incluído no `.gitignore`):

```env
ANTHROPIC_API_KEY=sk-ant-api03-...
```

Em produção, a recomendação é colocar um proxy backend entre o app e a API da Anthropic, para que a chave nunca saia do servidor. O projeto inclui exemplo desse proxy em .NET.

## Roadmap

- [ ] Setup do projeto e do banco local
- [ ] Cadastro de veículos e histórico
- [ ] Cliente HTTP da Claude API
- [ ] Engenharia de prompts para recomendação de manutenção
- [ ] Tela de chat com streaming de resposta
- [ ] Notificações de lembrete
- [ ] Proxy backend opcional em .NET
- [ ] Testes unitários do prompt builder

## Como executar

```bash
cp .env.example .env  # e preencha sua ANTHROPIC_API_KEY
flutter pub get
flutter run
```

## Licença

MIT
