# ISO/IEC 42001 gap analysis

## Determine the current state

- Determine the sources of information (who, where, ...)
- Choose appropriate data collection methods (see audit evidence-gathering methods)
- Conduct a thorough analysis on the gathered data
- Document the current state; processes, methods, performance indicators, insights
- Assess against objectives
- Identify preliminary gaps (initial areas requiring attention)

## Maturity-based assessment

| Level | Meaning                                                                                                                                                        |
| :---: | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   0   | **Nonexistent** - No identifiable processes are recognized.                                                                                                    |
|   1   | **Initial** - Some processes exist but are not standardized.                                                                                                   |
|   2   | **Managed** - Uniform procedures exist, but are not trained or communicated; implementation relies on personal knowledge.                                      |
|   3   | **Defined** - Procedures are standardized, documented, trained, and communicated, but are limited to individual initiatives.                                   |
|   4   | **Quantitatively managed** - Processes are monitored and measured, improved continuously, and corrected when ineffective; automation remains limited.          |
|   5   | **Optimized** - Processes follow best practices and improve continuously through automated, integrated workflows that support efficiency and rapid adaptation. |

## Conformity-based assessment

| Label              | Meaning                                            | Symbol |
| :----------------- | :------------------------------------------------- | :----: |
| Conforms           | Meets the requirement fully                        |   C    |
| Partially Conforms | Some elements missing or incomplete                |   PC   |
| Does Not Conform   | Requirement not addressed                          |   NC   |
| Not Applicable     | Control not applicable with justification required |  N/A   |



## Example presentation

**Organization** </br>
**Assessment Team** </br>
**Date of Assessment** </br>
**Purpose of the report** </br>
**AI System(s) in Scope** </br>
**Methodology**


| Clause | Requirement                                                    | Maturity | Conformity | Evidence | Gap description | Recommendation (if applicable) |
| :----: | :------------------------------------------------------------- | :------: | :--------: | :------- | :-------------- | :----------------------------- |
|  4.1   | Understanding the organization and its context                 |    3     |     C      | ...      | ...             | ...                            |
|  4.2   | Understanding the needs and expectations of interested parties |   ...    |    ...     | ...      | ...             | ...                            |
|  4.3   | ...                                                            |   ...    |    ...     | ...      | ...             | ...                            |

| Area  | Requirement  | Applicable | Maturity | Conformity | Evidence | Gap description | Recommendation (if applicable) |
| :---: | :----------- | :--------- | :------: | :--------: | :------- | :-------------- | :----------------------------- |
|  A.2  | Policy       | Y          |    3     |     C      | ...      | ...             | ...                            |
|  A.3  | Organization | Y          |   ...    |    ...     | ...      | ...             | ...                            |
|  A.4  | ...          | ...        |   ...    |    ...     | ...      | ...             | ...                            |

</br>

```mermaid
radar-beta
  axis Context["4 Context of the organization"], Leadership["5 Leadership"], Planning["6 Planning"], Support["7 Support"], Operation["8 Operation"], Evaluation["9 Performance evaluation"], Improvement["10 Improvement"]
  curve Current["Maturity"]{3, 2, 2, 1, 4, 2, 1}
  curve Target["Target level"]{3, 3, 3, 3, 3, 3, 3}
  min 0
  max 5
  graticule polygon
```


```mermaid
%%{init: {"themeVariables": {"radar": {"curve1Color": "#2563eb", "curve2Color": "#7e22ce"}}}}%%
radar-beta
  axis Policy["A.2 Policies related to AI"], Organization["A.3 Internal organization"], Resources["A.4 Resources for AI systems"], Impacts["A.5 Assessing impacts of AI systems"], Lifecycle["A.6 AI system life cycle"], Data["A.7 Data for AI systems"], Information["A.8 Information for interested parties"], Use["A.9 Use of AI systems"], ThirdParty["A.10 Third-party and customer relationships"]
  curve Current["Maturity"]{3, 0, 0, 0, 0, 0, 0, 0, 0}
  curve Target["Target level"]{3, 3, 3, 3, 3, 3, 3, 3, 3}
  min 0
  max 5
  graticule polygon
```
</br>

**Maturity and conformity by clause**
| Area         | Maturity | C    | PC   | NC   | N/A  |
| :----------- | :------- | :--- | :--- | :--- | :--- |
| 4 Context    | 3        | 3    | 0    | 0    | 0    |
| 5 Leadership | ...      | ...  | ...  | ...  | ...  |
| ...          | ...      | ...  | ...  | ...  | ...  |
| All clauses  | ...      | ...  | ...  | ...  | ...  |
							
**Maturity and conformity by Annex A domain**						
| Area             | Maturity | C    | PC   | NC   | N/A  |
| :--------------- | :------- | :--- | :--- | :--- | :--- |
| A.2 Policy       |          | 3    | 2    | 1    | 0    | 0   |  |
| A.3 Organization |          | ...  | ...  | ...  | ...  | ... |
| ...              |          | ...  | ...  | ...  | ...  | ... |
| All controls     |          | ...  | ...  | ...  | ...  | ... |
