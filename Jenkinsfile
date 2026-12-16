@Library('nstut-ci') _

pipeline {
    agent { label 'ci-role-general && ci-os-linux && ci-size-4g' }
    options { timestamps(); disableConcurrentBuilds(); timeout(time: 45, unit: 'MINUTES') }
    parameters {
        booleanParam(name: 'RUN_NATIVE_GAMETESTS', defaultValue: true,
            description: 'Required for release acceptance: isolate Forge GameTests on qualified >=4 GiB Linux general worker.')
    }
    stages {
        stage('Verify Java 17 toolchain') {
            steps {
                script {
                    def jdk17 = env.JAVA_HOME_17?.trim()
                    if (!jdk17) { error('Qualified Linux worker is missing JAVA_HOME_17') }
                    env.JAVA_HOME = jdk17
                    env.PATH = "${jdk17}/bin:${env.PATH}"
                    sh '''set -eu
                        test -x "$JAVA_HOME/bin/java"
                        test -x "$JAVA_HOME/bin/javac"
                        java_version=$("$JAVA_HOME/bin/java" -version 2>&1)
                        javac_version=$("$JAVA_HOME/bin/javac" -version 2>&1)
                        printf '%s\n%s\n' "$java_version" "$javac_version"
                        printf '%s\n' "$java_version" | grep -Eq 'version "17([.]|")'
                        printf '%s\n' "$javac_version" | grep -Eq '^javac 17([.]|$)'
                    '''
                    env.GRADLE_USER_HOME = env.GRADLE_USER_HOME ?: pwd(tmp: true) + '/native-gradle-cache'
                    nstutToolCache.restore(downloads: env.GRADLE_USER_HOME)
                    env.MOD_GRADLE_INIT = pwd(tmp: true) + '/fresh-evidence.gradle'
                    writeFile file: env.MOD_GRADLE_INIT, text: libraryResource('minecraft-mods/fresh-evidence.gradle')
                }
            }
        }
        stage('Java core + coverage') {
            steps { sh 'chmod +x gradlew && ./gradlew :core:check --init-script "$MOD_GRADLE_INIT" --no-daemon --console=plain --max-workers=2' }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'core/build/test-results/test/*.xml'
                    archiveArtifacts artifacts: 'core/build/reports/jacoco/test/**,core/build/reports/tests/test/**', allowEmptyArchive: true
                }
            }
        }
        stage('Forge 1.20.1 build') {
            steps { sh './gradlew :forge:build --init-script "$MOD_GRADLE_INIT" --no-daemon --console=plain --max-workers=2' }
            post { success { archiveArtifacts artifacts: 'forge/build/libs/*.jar', fingerprint: true } }
        }
        stage('Native Forge GameTests (release gate)') {
            when { expression { return params.RUN_NATIVE_GAMETESTS } }
            steps { sh './gradlew -PnativeCoverage=true :forge:runGameTestServer --init-script "$MOD_GRADLE_INIT" --no-daemon --console=plain --max-workers=1' }
            post { always { archiveArtifacts artifacts: 'forge/run-gametest/logs/*.log', allowEmptyArchive: true } }
        }
        stage('Fluid Logistics 1.3.2 native coexistence') {
            when { expression { return params.RUN_NATIVE_GAMETESTS } }
            steps { sh './gradlew -PnativeCoverage=true -PwithFluidLogistics=true :forge:runGameTestServer --init-script "$MOD_GRADLE_INIT" --no-daemon --console=plain --max-workers=1' }
            post { always { archiveArtifacts artifacts: 'forge/run-gametest-fluid/logs/*.log', allowEmptyArchive: true } }
        }
        stage('Forge adapter native coverage') {
            when { expression { return params.RUN_NATIVE_GAMETESTS } }
            steps { sh './gradlew :forge:nativeForgeCoverageReport --init-script "$MOD_GRADLE_INIT" --no-daemon --console=plain --max-workers=1' }
            post { always { archiveArtifacts artifacts: 'forge/build/reports/jacoco/nativeForgeCoverageReport/**,forge/build/jacoco/forge-*.exec', allowEmptyArchive: true } }
        }
    }
    post {
        always {
            script { nstutToolCache.save(downloads: env.GRADLE_USER_HOME) }
            archiveArtifacts artifacts: 'core/build/reports/jacoco/test/**,core/build/test-results/test/*.xml,forge/build/libs/*.jar', allowEmptyArchive: true, fingerprint: true
        }
    }
}
