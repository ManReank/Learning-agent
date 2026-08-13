# Learning Agent

Learning Agent is a personal learning automation system designed to help manage, organize, and track the learning process.

The project is primarily an infrastructure and automation learning project. It is developed and operated as a real service rather than a simple local application.

## Goals

The system is intended to automate parts of the learning workflow:

- study schedule planning
- study reminders
- learning material distribution
- syllabus and learning plan generation
- task generation
- progress tracking
- review and feedback
- learning history
- integration with external services
- LLM-assisted learning

The initial focus is not building a complex frontend. The system is intended to be operated through external interfaces such as Telegram and integrated services.

## Planned Integrations

```text
                    Learning Agent
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
        LLM           Notion          Calendar
      Provider           |               |
          |              |               |
          +--------------+---------------+
                         |
                         v
                      Telegram
