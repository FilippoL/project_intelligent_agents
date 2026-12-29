# Student course recommendation agent

Group 7 coursework for the MSc Artificial Intelligence at Utrecht University (September to October 2019): a goal-based agent that recommends course packages to students. It queries an OWL ontology (Owlready2), asks for preferences and restrictions in a dialogue, ranks packages and uses a trust system.

The design and evaluation are in [the final report](IntelligentAgentsFinalReport.pdf); the assignment is in [the project brief](ProjectBrief.pdf).

Status: finished coursework, not maintained or re-verified since 2019.

## Run

```sh
pip install -r requirements.txt
python3 main.py
```

`quickstart.py` adds events to Google Calendar. To use it, create your own OAuth client and put its `credentials.json` in `data/`.

## Layout

| Path | Content |
|---|---|
| `main.py` | entry point, runs the state machine |
| `StateMachine.py` | dialogue states: strict filters, preferences, intermediate results, final packages, comparison with random and filter-only agents |
| `Student.py`, `onto_agent.py`, `trust_system.py` | student model, ontology queries, trust |
| `ontology.owl`, `ultimate_ontology.owl` | course ontologies |

## Credits

Filippo M. Libardi, Mikhail Ternyuk, Olusanmi A. Hundogan, Samuel Galanakis and Sorin Dragan. This is a fork of [Olu93/project_intelligent_agents](https://github.com/Olu93/project_intelligent_agents). No licence has been chosen.
