# Workshop self-test questions

After each task, pause to answer its questions and discuss them if you wish. These questions are for reflection, not grading. If you are unsure, leave a blank and discuss it or return to it later.

## After Task 1: Get started with a coding agent and explore the data

1. Which operating system runs inside the workshop's GitHub Codespace? Choose one.
   - [ ] a. Windows
   - [ ] b. macOS
   - [ ] c. Linux
   - [ ] d. Not sure

2. Depending on its permissions and settings, a coding agent can:
   - Read files
   - ____________________ files
   - ____________________ commands
   - Search the web
   - Use MCP servers (Cline extension; not covered in this workshop)

3. Which tools did you use?
   - Editor or IDE (for example, VS Code or Cursor): ____________________
   - Coding-agent tool or extension (for example, Cline, GitHub Copilot or Codex): ____________________
   - Language model (for example, GPT or Claude): ____________________

4. What does one row in a GWAS summary statistics file represent? Choose one.
   - [ ] a. A genetic variant and its association result
   - [ ] b. One person's genome
   - [ ] c. A list of genes
   - [ ] d. Not sure

5. The coronary atherosclerosis (CAS) file contains records with p-values below 0.05; the ischaemic heart disease (IHD) file contains records with p-values below __________. Check the GWAS README if needed.

## After Task 2: Ask an agent to write code and check for mistakes

1. What did you ask the agent to do? Select all that apply.
   - [ ] Inspect input files
   - [ ] Write code
   - [ ] Run code
   - [ ] Check an assumption against reference data
   - [ ] Other: ____________________

2. Did the agent report that its code ran successfully? [ ] Yes  [ ] No  [ ] Not sure

3. Was the resulting Miami plot scientifically correct? [ ] Yes  [ ] No  [ ] Not sure

4. Which of these did you do during the task? Select all that apply.
   - [ ] Monitor token or context usage
   - [ ] Start a new agent conversation or task
   - [ ] Compact or summarize the conversation context
   - [ ] None of these  [ ] Not sure

5. Which of these Git commands did you or your agent use to inspect work? Select all that apply.
   - [ ] `git status`  [ ] `git diff`  [ ] `git log`
   - [ ] Other: ____________________  [ ] Not sure

6. Discuss with other participants who used a different model, or try another model if you have time. Did you notice a difference in the models' responses or actions?
    ___________________________________________________________________.

7. The three columns used for the plot are ____________________________,
   ______________________________ and ________________________________.

8. In your plot, the study shown on top is __________ and the study shown on the bottom is __________.

9. How many chromosomes appear in your genome-wide plot? __________. Are chromosomes X (sometimes coded 23) and Y (sometimes coded 24) present? X: __________; Y: __________. Check the input chromosome labels and your plot.

10. The reference checks suggest that CAS uses build __________ and IHD uses build __________.

## After Task 3: Split the work into stages and review it

1. Why split the work into conversion and plotting steps? Select all that apply.
   - [ ] Make each step easier to review
   - [ ] Check the conversion before using its output
   - [ ] Keep each agent task focused and limit how long it works on each step
   - [ ] Guarantee that the agent cannot make mistakes
   - [ ] Not sure

2. Consider these prompts for the conversion step. Which gives the agent enough direction while leaving room to choose an implementation? Choose one.
   - [ ] a. “Fix the data.”
   - [ ] b. “Convert CAS positions from GRCh37 to GRCh38 with liftOver; save the converted and unmapped records in `task3/`.”
   - [ ] c. “Write exactly these variable names and statements, in this order: …”
   - [ ] d. Not sure

3. While the agent is working, what might prompt you to stop it and check its work? Select all that apply.
   - [ ] It is changing files unrelated to the task.
   - [ ] It keeps repeating unsuccessful attempts.
   - [ ] It is running a command you did not intend or understand.
   - [ ] It started installing tools that are missing from the computing environment.
   - [ ] Not sure

4. Which of these Git commands did you or your agent use to record work? Select all that apply.
   - [ ] `git add`  [ ] `git commit`
   - [ ] Other: ____________________  [ ] Not sure

5. What did you notice when reviewing the agent's code or output? Select all that apply.
   - [ ] Code that was difficult to follow or combined too many steps
   - [ ] Slow execution or a possible performance issue, such as a Python loop over many rows
   - [ ] A choice or result that needed further checking
   - [ ] The code and output were clear to me
   - [ ] I have not reviewed them yet
   - [ ] Other: ____________________

6. The study whose positions were converted was _______________________.

7. Its positions were converted from build GRCh37 (also called hg__________) to GRCh38 (also called hg__________).

8. The tool used for coordinate conversion was ________________________.

9. To highlight the remaining limitations, strike out the statements that do **not** apply to coordinate conversion:
   - a. It changes the coordinate system used for CAS positions.
   - b. It makes CAS positions comparable with IHD positions on GRCh38.
   - c. It updates allele codes to match the target genome build.
   - d. It guarantees that every CAS position can be mapped.

## After Task 4: Work with limited data access

1. What is a sandbox in the context of a coding agent? Choose one.
   - [ ] a. An environment that can restrict what the agent's commands access, including files and the network
   - [ ] b. A separate conversation where the agent plans its work
   - [ ] c. A tool that automatically reviews every change
   - [ ] d. Not sure

2. Approval settings determine which actions need user consent; sandbox settings restrict what actions can access. Discuss how manual approval and auto-approval interact with the sandbox in your agent.

3. What context can help an agent write code without access to the data? Select all that apply.
   - [ ] Existing code and specification
   - [ ] File paths and formats
   - [ ] Column names, genome builds and coordinate conventions
   - [ ] Information about the computational environment
   - [ ] Not sure

4. Which Git commands did you use to set up or transfer work between environments? Select all that apply.
   - [ ] `git clone`  [ ] `git push`  [ ] `git pull`
   - [ ] Other: ____________________  [ ] Not sure

5. What does DUA stand for? ____________________. Before giving an agent access to research data, check the DUA and where information is sent.

6. Where were the data kept, and where did you develop and run the code?

## After Task 5: Software best practices

1. Consider the following review findings. Discuss their relative importance.
   - [ ] Code that disagrees with the specification
   - [ ] A specification requirement that could lead to incorrect results
   - [ ] Duplicated code
   - [ ] Unnecessary complexity
   - [ ] Long functions that are difficult to follow
   - [ ] Preprocessing, analysis and plotting mixed together
   - [ ] Custom code where an existing tool could be used

2. If the code or tests disagree with the specification, which should the agent treat as the source of truth for intended behavior? Choose one.
   - [ ] a. The specification
   - [ ] b. The code
   - [ ] c. The tests
   - [ ] d. Not sure

3. What should an agent do if the specification is unclear or inconsistent? Choose one.
   - [ ] a. Pause and ask for clarification
   - [ ] b. Change the specification without asking
   - [ ] c. Make its best guess and proceed
   - [ ] d. Not sure

4. Which practices did you try? Select all that apply.
   - [ ] Write and run unit tests
   - [ ] Add `AGENTS.md`
   - [ ] Run tests with GitHub Actions
   - [ ] Write a changelog
   - [ ] Other: ____________________  [ ] Not sure

5. What belongs in `AGENTS.md`, and what would be better kept elsewhere? Discuss.
