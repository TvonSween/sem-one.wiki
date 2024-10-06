### Requirements

The requirements outline four types of reports:

- Country
- City
- Capital
- Population

---

### Reports

Reports are generated and stored in the `tmp` folder using the `Reports` class. For more details, see [this link](https://github.com/TvonSween/sem-one/blob/aeb282830fc5770b693cc64e798e10a939be0ec3/src/main/java/com/napier/devops/Reports.java#L21). We will create a separate class for each type of report in the `reports` folder.

**Step 1:** Copy the `reports > CountriesList.java` template file to create a new file called `CitiesList.java`. Modify the relevant columns to reflect the City report template.

![Cities Report Template](https://github.com/user-attachments/assets/79606d42-c2a8-472b-ac5d-34cc2f468f60)

**Step 2:** In the `helpers > UserSelectionService.java` class, map the report template to the corresponding requirement ID (`questionId`) provided in the assessment. In the example below, we have established mappings for requirements 1 and 4 to the associated instance of the `CountriesList` class. The first parameter is the title of the generated report, and the second is the SQL query.

![Mapping Example](https://github.com/user-attachments/assets/17152e29-37ed-4f56-99f3-86d45bec0229)

**Step 3:** Finally, add the requirement ID (`questionId`) to the `questionsExtraUserInput` method. This method indicates the flow that should prompt for user input -N.

![User Input Method](https://github.com/user-attachments/assets/658d7fde-d06a-4fb2-9402-d5d2130f8ed9)
