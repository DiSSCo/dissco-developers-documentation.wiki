A small overview of assumptions that are being made by the Translator.

- Agents. Sees `|` and `&` as separators between agents and will create separate agent object for it. When ID and Name are provided (recordedBy and recordedByID) it is combined. When multiple agents are present it assumes order, the first name is coupled to the first ID. If ID and names are not equal in items, it will take the one with the most items and ignore the other field (will log a warning)
- IDs metadata. See 