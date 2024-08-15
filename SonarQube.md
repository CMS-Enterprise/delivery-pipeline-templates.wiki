# Introduction

# SonarQube Integration

# Onboarding

# New Repository Integraton

# Adding Code Coverage and Quality Gates

[SonarQube Code Coverage Documentation](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/test-coverage/overview/)

When using the SAST Pipeline, the unit test is NOT run during the SonarQube Stage so the code coverage artifact must be passed in as an artifact.

See SonarQubes Code Coverage documentation for language specific details.


## Java Code Coverage

Maven generates the coverage file in the `target` directory post unit test run.

```groovy
    stage('Test') {
      parallel {
        stage('Unit Test') {
          steps {
            container('maven') {
              dir('java-server') {
                sh 'mvn --no-transfer-progress clean test jacoco:report' // <--- Generate Test Coverage file
                archiveArtifacts artifacts: 'target/**/*', allowEmptyArchive: true // <--- Archive Test Coverage
              }
            }
          }
        }
        stage('SAST') {
          steps {
            script {
              def sastParameters = [
                string(name: 'git_repository', value: "${scm.userRemoteConfigs[0].url}"),
                string(name: 'git_credentials', value: "${scm.userRemoteConfigs[0].credentialsId}"),
                string(name: 'git_commit', value: "${GIT_COMMIT}"),
                string(name: 'git_branch', value: "${env.GIT_BRANCH}"),
                string(name: 'copy_artifacts_job_name', value: "${env.JOB_NAME}"),
                string(name: 'copy_artifacts_build_number', value: "${env.BUILD_NUMBER}"),
                string(name: 'copy_artifacts_filter', value: 'target/**/*') // <--- Pass as SAST Pipeline Parameter
              ]

              if (env.CHANGE_ID) {
                sastParameters.add(string(name: 'git_change_id', value: "${env.CHANGE_ID}"))
              }

              build(job: 'Java Server SAST', wait: true, propagate: true, parameters: sastParameters)
            }
          }
        }
      }
    }

```

## Python Code Coverage

## Go Code Coverage Example

```groovy
    stage ('Test') {
      steps {
        container('go') {
          dir('go-server') {
            sh 'go test -coverprofile=coverage.out ./...' // <--- Generate Coverage File
            archiveArtifacts artifacts: "coverage.out", allowEmptyArchive: true // <--- Create an Archive of the file
          }
        }
      }
    }

    stage('SAST') {
      steps {
        script {
          def sastParameters = [
            string(name: 'git_repository', value: "${scm.userRemoteConfigs[0].url}"),
            string(name: 'git_credentials', value: "${scm.userRemoteConfigs[0].credentialsId}"),
            string(name: 'git_commit', value: "${GIT_COMMIT}"),
            string(name: 'git_branch', value: "${env.GIT_BRANCH}"),
            string(name: 'copy_artifacts_job_name', value: "${env.JOB_NAME}"),
            string(name: 'copy_artifacts_build_number', value: "${env.BUILD_NUMBER}"),
            string(name: 'copy_artifacts_filter', value: 'coverage.out') // <--- Pass the artifact as an argument to the SAST pipeline
          ]

          if (env.CHANGE_ID) {
            sastParameters.add(string(name: 'git_change_id', value: "${env.CHANGE_ID}"))
          }

          build(job: 'Go Server SAST', wait: true, propagate: true, parameters: sastParameters)
        }
      }
    }
```

# References