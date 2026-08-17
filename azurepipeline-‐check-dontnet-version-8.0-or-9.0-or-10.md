trigger:
  branches:
    include:
      - main

variables:
  Major: 1
  Minor: 0

name: $(Major).$(Minor)$(Rev:.r)

stages:
  - stage: Build
    jobs:
      - job: Build
        pool:
          vmImage: 'windows-latest'
        variables:
          buildConfiguration: 'Release'
          PackageVersion: '$(build.buildNumber)'
        steps:

          # ── Restore ────────────────────────────────────────────────────────

          - task: UseNode@1
            displayName: 'Use Node.js 20.x'
            inputs:
              version: '20.x'

          - script: npm install -g allure-commandline
            displayName: 'Install Allure CLI'

          - task: DotNetCoreCLI@2
            displayName: 'Restore solution'
            inputs:
              command: restore
              projects: '**/Expleo.Playwright.AI.SelfHealing.slnx'

          # ── Build ──────────────────────────────────────────────────────────

          - task: DotNetCoreCLI@2
            displayName: 'Build solution 🧱'
            inputs:
              command: build
              projects: '**/Expleo.Playwright.AI.SelfHealing.slnx'
              arguments: '--configuration $(buildConfiguration) --no-restore'

          # ── Test ───────────────────────────────────────────────────────────

          - script: >-
              dotnet test Expleo.Playwright.AI.SelfHealing.Tests/Expleo.Playwright.AI.SelfHealing.Tests.csproj
              --configuration $(buildConfiguration)
              --no-build
              --logger trx
              --collect:"XPlat Code Coverage"
            displayName: 'Run unit tests 🧪'
            env:
              ALLURE_RESULTS_DIRECTORY: $(Build.SourcesDirectory)/Expleo.Playwright.AI.SelfHealing.Tests/bin/$(buildConfiguration)/net10.0/allure-results
            condition: succeededOrFailed()

          # ── Publish native test results (Azure DevOps Tests tab) ───────────

          - task: PublishTestResults@2
            displayName: 'Publish test results 📊'
            inputs:
              testResultsFormat: VSTest
              testResultsFiles: '**/*.trx'
              mergeTestResults: true
              failTaskOnFailedTests: true
            condition: succeededOrFailed()

          # ── Allure report ──────────────────────────────────────────────────

          - task: PublishAllureReport@1
            displayName: 'Publish Allure report 📋'
            inputs:
              allureVersion: '2.32.0'
              testResultsDir: '$(Build.SourcesDirectory)/Expleo.Playwright.AI.SelfHealing.Tests/bin/$(buildConfiguration)/net10.0/allure-results'
              reportName: 'Unit Test Report'
            condition: succeededOrFailed()

          # ── Code coverage ──────────────────────────────────────────────────

          - task: PublishCodeCoverageResults@2
            displayName: 'Publish coverage results (Azure DevOps)'
            inputs:
              summaryFileLocation: '**/coverage.cobertura.xml'
            condition: always()

          # ── Pack / publish (main branch only) ─────────────────────────────

          - task: DotNetCoreCLI@2
            displayName: 'Package Expleo.Playwright.AI.SelfHealing 📦'
            inputs:
              command: pack
              packagesToPack: '**/Expleo.Playwright.AI.SelfHealing.csproj'
              versioningScheme: byBuildNumber
              arguments: '--configuration $(buildConfiguration) --no-build --output $(Build.ArtifactStagingDirectory)'
            condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))

          - task: CopyFiles@2
            displayName: 'Copy source files to staging'
            inputs:
              SourceFolder: '$(Build.SourcesDirectory)'
              Contents: |
                **/*
                !.git/**/*
              TargetFolder: '$(Build.ArtifactStagingDirectory)'
            condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))

          - task: PublishBuildArtifacts@1
            displayName: 'Publish drop artifact 📤'
            inputs:
              PathtoPublish: '$(Build.ArtifactStagingDirectory)'
              ArtifactName: 'drop'
              publishLocation: Container
            condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))

          - task: DotNetCoreCLI@2
            displayName: 'Push NuGet to feed 🚀'
            inputs:
              command: push
              packagesToPush: '$(Agent.BuildDirectory)/**/Expleo.Playwright.AI.SelfHealing*.nupkg'
              nuGetFeedType: internal
              publishVstsFeed: '01058f80-a1af-46f3-9f77-3348718abf91'
            condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))