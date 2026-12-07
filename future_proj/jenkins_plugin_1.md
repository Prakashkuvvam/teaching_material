# **Project Plan: Jenkins Restic Backup Plugin**

I recommend treating this as a proper open-source engineering project, not just a Jenkins Pipeline wrapper around the Restic CLI.

The goal is to build a **production-ready Jenkins plugin that enables teams to back up, manage, verify, and restore Linux servers using Restic through Jenkins.**

We'll develop it incrementally, with a working and testable deliverable at the end of every phase.

Project vision

# **Restic Jenkins Plugin**

**Secure infrastructure backup and recovery, integrated with Jenkins.**

# **10**

Development phases

# **v1.0**

Target release

# **Java**

Jenkins plugin

# **Restic**

Backup engine

## **1. Project objectives**

By the end of this project, a Jenkins administrator should be able to:

1. Configure one or more Restic repositories.
2. Connect to local Jenkins agents and remote Linux servers.
3. Execute full and incremental backups.
4. Manage snapshots.
5. Restore files, directories, or complete backups.
6. Configure backup retention policies.
7. Verify backup repository integrity.
8. Monitor backup operations from Jenkins.
9. Receive notifications when backups fail.
10. Automate backup and recovery using Jenkins Pipelines.

**Primary design principle:** Restic handles backup operations; Jenkins handles orchestration, credentials, scheduling, execution, and reporting.

## **2. Development roadmap**

I suggest a 10-phase roadmap, divided into four major stages.

## **Stage 1 — Foundation**

Phases 1–3

1. **Phase 1: Research and requirements**

   Understand Restic capabilities, Jenkins plugin architecture, supported storage backends, and security requirements.
2. **Phase 2: Development environment**

   Create the Maven plugin project, configure Java, Jenkins test harness, local Jenkins, and Restic.
3. **Phase 3: Restic execution engine**

   Implement command execution, version detection, repository validation, JSON output parsing, logging, and error handling.

## **Stage 2 — Core functionality**

Phases 4–6

1. **Phase 4: Backup management**

   Repository initialization, backup, exclusions, tags, and backup summaries.
2. **Phase 5: Snapshot and restore**

   List snapshots, inspect snapshots, restore complete backups, and restore individual files.
3. **Phase 6: Retention and integrity**

   Forget, prune, repository checks, retention policies, and verification.

## **Stage 3 — Jenkins integration**

Phases 7–8

1. **Phase 7: Jenkins Pipeline integration**

   Custom Pipeline steps, credentials integration, build status, and console reporting.
2. **Phase 8: Remote server support**

   SSH-based execution, remote server configuration, multiple targets, and server-level results.

## **Stage 4 — Production readiness**

Phases 9–10

1. **Phase 9: UI, reporting and notifications**

   Jenkins configuration pages, backup history, reports, Slack and email integration.
2. **Phase 10: Release and community**

   Security review, compatibility tests, documentation, GitHub release, and Jenkins plugin publishing.

## **3. Detailed phase-wise implementation plan**

| Phase               | Main deliverable                | Estimated time |
| ------------------- | ------------------------------- | -------------- |
| 1. Research         | Technical specification         | 2–3 days       |
| 2. Setup            | Working plugin skeleton         | 2–3 days       |
| 3. Execution engine | Restic Java executor            | 4–5 days       |
| 4. Backup           | Working backup operation        | 4–5 days       |
| 5. Restore          | Snapshot and restore operations | 4–5 days       |
| 6. Retention        | Retention and integrity         | 3–4 days       |
| 7. Pipeline         | Jenkins Pipeline integration    | 4–5 days       |
| 8. Remote           | Remote Linux support            | 5–7 days       |
| 9. UI/reporting     | Configuration and reporting     | 4–5 days       |
| 10. Release         | Testing and publishing          | 4–5 days       |

Estimated total: approximately 6–8 weeks of focused development, depending on available daily time and integration complexity.

### **Phase 1 — Research and requirements**

Before writing code, study the following:

**Restic**

- Repository initialization.
- Backup and snapshot creation.
- Incremental backup and deduplication.
- Restore operations.
- Forget and prune.
- Check and repair limitations.
- JSON output and exit codes.
- Repository locking and concurrency.

**Jenkins**

- Jenkins plugin development.
- Maven HPI packaging.
- Jenkins Credentials API.
- Pipeline Step API.
- Agent execution using Launcher and FilePath.
- Jenkins plugin testing.

Deliverable: `PROJECT_REQUIREMENTS.md` and `TECHNICAL_DESIGN.md`.

### **Phase 2 — Project initialization**

Create the repository:

```
restic-jenkins-plugin/
├── pom.xml
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── docs/
│   ├── architecture.md
│   ├── installation.md
│   ├── configuration.md
│   └── development.md
├── src/
│   ├── main/
│   ├── test/
│   └── testFixtures/
└── .github/
    └── workflows/
```

Deliverable: A Jenkins plugin that builds, runs locally, and passes an initial test.

### **Phase 3 — Restic execution engine**

This is the foundation of the entire project.

Build the following components:

| Component            | Responsibility                   |
| -------------------- | -------------------------------- |
| ResticDetector       | Detect Restic binary and version |
| ResticCommandBuilder | Safely construct arguments       |
| ResticExecutor       | Execute on Jenkins agents        |
| ResticEnvironment    | Prepare repository credentials   |
| ResticOutputParser   | Parse JSON output                |
| ResticResult         | Standardized execution result    |
| ResticException      | Handle execution errors          |

Define a common execution result:

```
public class ResticResult {
    private boolean successful;
    private int exitCode;
    private String operation;
    private String message;
    private String snapshotId;
    private long duration;
}
```

This should become the common response model for backup, restore, and repository operations.

**Acceptance criteria:**

- Restic is detected on an agent.
- Unsupported versions are handled.
- Commands execute on the agent, not the controller.
- Standard output and error are captured safely.
- Secrets never appear in logs.
- Interrupted jobs terminate their child processes correctly.

### **Phase 4 — Backup implementation**

Implement these operations:

```
resticInit()
resticBackup()
resticSnapshots()
```

Initial backup configuration:

```
resticBackup(
    repository: 's3:s3.amazonaws.com/company-backups',
    credentialsId: 'restic-prod',
    paths: ['/etc', '/var/www'],
    exclude: ['/var/www/cache'],
    tags: ['production', 'daily']
)
```

Deliverable: A working Jenkins Pipeline that creates a Restic snapshot and displays its ID.

Note: Restic automatically deduplicates data across snapshots. Your plugin should describe subsequent backups as incremental/deduplicated rather than implementing a separate incremental backup engine.

### **Phase 5 — Snapshot and restore**

Implement:

```
resticSnapshots()
resticSnapshotInfo()
resticRestore()
```

Support:

- Latest snapshot.
- Snapshot ID.
- Restore to custom destination.
- Restore selected paths.
- Dry-run or preview where supported.
- Restore result reporting.

Deliverable: Back up a directory, delete its contents in a disposable test environment, restore it, and compare the restored files against the originals.

### **Phase 6 — Retention and integrity**

Implement:

```
resticForget()
resticPrune()
resticCheck()
```

Allow users to define policies:

```
retention {
    keepDaily 7
    keepWeekly 4
    keepMonthly 6
    keepYearly 1
}
```

Make destructive operations explicit and provide a preview of snapshots selected for removal before executing retention.

Deliverable: A tested retention policy and repository integrity workflow.

## **4. Architecture to follow**

I recommend this architecture for the first production-ready version.

**Jenkins Controller**

Pipeline orchestration · Job scheduling · Configuration

**Restic Jenkins Plugin**

Pipeline Steps · Credentials · Configuration · Reporting

**Jenkins Agent A**

Restic executor

Linux server 1

**Jenkins Agent B**

Restic executor

Linux server 2

**Restic Backup Engine**

Backup · Restore · Snapshot · Check · Retention

**S3**

**SFTP**

**Local**

One architectural distinction is important:

- **Source server:** The machine whose files need to be backed up.
- **Jenkins agent:** The machine executing Restic.
- **Repository backend:** The location where Restic stores snapshots.

These can be three different machines.

For the first release, I recommend supporting local agent execution. For remote backups, prefer installing a Jenkins agent on the source server or using a carefully designed SSH execution module. This avoids incorrectly assuming that Restic's SFTP repository support also means it can read arbitrary remote source directories.

## **5. Technical decisions to finalize**

These decisions will prevent architectural changes later.

| Area                | My recommendation                          |
| ------------------- | ------------------------------------------ |
| Language            | Java                                       |
| Build               | Maven                                      |
| Jenkins integration | Pipeline Step API                          |
| Backup engine       | External Restic binary                     |
| Execution           | Jenkins agent                              |
| Credentials         | Jenkins Credentials API                    |
| Configuration       | Jenkins global and job-level configuration |
| Output              | Restic JSON                                |
| Testing             | JUnit + Jenkins Test Harness               |
| CI                  | GitHub Actions                             |
| Documentation       | Markdown                                   |

### **Security requirements from day one**

Do not leave security until the final release.

- Never expose repository passwords in build logs.
- Never store credentials as plain-text plugin configuration.
- Validate backup and restore paths.
- Protect destructive operations such as forget and prune.
- Use least-privilege credentials.
- Handle process termination and timeouts.
- Prevent concurrent maintenance operations from damaging repository workflows.
- Test behavior when agents disconnect.
- Avoid running Restic with unnecessarily elevated privileges.

## **6. Testing and quality strategy**

Create a dedicated test environment:

**Local development lab**

**Jenkins**

Controller

**Ubuntu**

Jenkins agent

**Restic**

Local test repository

**Test data**

Sample files and folders

Every feature should have three kinds of tests:

1. **Unit tests:** Test command construction, parsing, configuration, and validation.
2. **Integration tests:** Execute real Restic operations against temporary repositories.
3. **Jenkins tests:** Verify Pipeline execution, credentials, agent behavior, and build results.

For backup software, test recovery as seriously as backup creation. A successful backup command does not prove that your recovery process works.

## **7. GitHub project management**

Use GitHub Issues and Milestones to track development.

Suggested milestones:

| Milestone           | GitHub label       |
| ------------------- | ------------------ |
| Project setup       | `foundation`       |
| Execution engine    | `core-engine`      |
| Backup and restore  | `backup-restore`   |
| Retention           | `retention`        |
| Jenkins integration | `jenkins-pipeline` |
| Remote execution    | `remote-support`   |
| Security and tests  | `security-testing` |
| Release             | `release`          |

Suggested branch strategy:

```
main
  |
  ├── develop
  |     |
  |     ├── feature/restic-executor
  |     ├── feature/backup-operation
  |     ├── feature/restore-operation
  |     ├── feature/snapshot-management
  |     ├── feature/retention-policy
  |     └── feature/pipeline-integration
  |
  └── release/v1.0.0
```

Use pull requests even when working alone. This will help maintain a clean development history and make it easier for other contributors to join.

# **8. Suggested weekly execution schedule**

Assuming you spend approximately 2–3 hours per day:

| Week   | Focus                    | Expected outcome                |
| ------ | ------------------------ | ------------------------------- |
| Week 1 | Research + project setup | Jenkins plugin skeleton         |
| Week 2 | Restic execution engine  | Java executor working           |
| Week 3 | Repository + backup      | First successful Jenkins backup |
| Week 4 | Snapshots + restore      | End-to-end recovery             |
| Week 5 | Retention + integrity    | Backup lifecycle management     |
| Week 6 | Pipeline + credentials   | Reusable Jenkins Pipeline steps |
| Week 7 | Remote server support    | Multiple server backups         |
| Week 8 | UI, tests, documentation | Release candidate               |

This is a target schedule, not a fixed deadline. If remote execution or security testing takes longer, prioritize correctness over speed.

# **9. Definition of done for version 1.0**

I would consider the first release ready when:

- Plugin installs successfully in a supported Jenkins version.
- Restic can be detected and executed on Jenkins agents.
- Multiple repository configurations are supported.
- Jenkins Credentials integration works securely.
- Backup operations work through Pipeline steps.
- Snapshots can be listed and inspected.
- Files and directories can be restored.
- Retention policies work correctly.
- Repository integrity checks work.
- Remote server backup is supported.
- Failed operations correctly fail Jenkins builds.
- Documentation includes installation and examples.
- Integration and security tests pass.
- No secrets are leaked in logs or reports.

# **10. What we should do first**

My suggestion is to avoid developing all ten phases simultaneously.

Let's follow this sequence:

**Immediate execution plan**

First milestone

1. **Create the project specification**

   Define functional requirements, non-functional requirements, architecture, and scope.
2. **Create the GitHub repository**

   `restic-jenkins-plugin`
3. **Generate the Jenkins plugin project**

   Configure Maven, Java, Jenkins plugin parent, and test harness.
4. **Implement the Restic executor**

   Build and test the Java-to-Restic execution layer.
5. **Complete the first end-to-end demonstration**

   Jenkins Pipeline → Restic backup → Local repository → Snapshot ID.

**My strongest recommendation:** Make the first milestone a working end-to-end backup, not a fancy Jenkins UI. Once that works reliably, everything else can build on the same execution engine.

One additional suggestion: keep the first release focused on Linux servers, and design the architecture so Windows support can be added later without rewriting the plugin.

## **Let's begin with Phase 1**

I can help create the initial project specification as a proper engineering document, including:

- Project overview and objectives.
- Functional and non-functional requirements.
- High-level architecture.
- Component-level design.
- Jenkins and Restic integration.
- Security requirements.
- API and Pipeline design.
- Development milestones.
- Testing strategy.
- Acceptance criteria.

This will serve as the project's technical blueprint and reference throughout development.
