def jmeterNodes = []

pipeline {

    agent none

    stages {

        stage('Discover JMeter Nodes') {

            agent any

            steps {

                script {

                    jmeterNodes = nodesByLabel(
                        label: 'jmeter',
                        offline: false
                    )

                    echo "Available JMeter Nodes: ${jmeterNodes}"

                    if (jmeterNodes.size() == 0) {
                        error "No online JMeter nodes found!"
                    }
                }
            }
        }

        stage('Cleanup Old Files') {

            agent any

            steps {

                bat '''
                @echo off

                if exist *.jtl del /q *.jtl

                if exist merged_results.jtl del /q merged_results.jtl

                if exist HTMLReport rmdir /s /q HTMLReport
                '''
            }
        }

        stage('Run JMeter on All Nodes') {

            steps {

                script {

                    def branches = [:]

                    for (def n in jmeterNodes) {

                        def nodeLabel = n.toString().trim()

                        branches[nodeLabel] = {

                            node(nodeLabel) {

                                echo "Running JMeter on ${nodeLabel}"

                                bat """
                                @echo off

                                echo Workspace = %WORKSPACE%

                                jmeter -n ^
                                -t "%WORKSPACE%\\Petstore_Merged_Updated.jmx" ^
                                -JNODE_NAME=${nodeLabel} ^
                                -l ${nodeLabel}.jtl
                                """

                                stash name: "${nodeLabel}-results",
                                      includes: "${nodeLabel}.jtl"

                                echo "Stashed ${nodeLabel}.jtl"
                            }
                        }
                    }

                    parallel branches
                }
            }
        }

        stage('Merge Results') {

            agent any

            steps {

                script {

                    for (def n in jmeterNodes) {

                        def nodeLabel = n.toString().trim()

                        unstash "${nodeLabel}-results"

                        echo "Unstashed ${nodeLabel}.jtl"
                    }

                    def mergeCmd = "@echo off\n"

                    mergeCmd += "if exist merged_results.jtl del /q merged_results.jtl\n"

                    boolean first = true

                    for (def n in jmeterNodes) {

                        def nodeLabel = n.toString().trim()

                        if (first) {

                            mergeCmd += "copy ${nodeLabel}.jtl merged_results.jtl\n"

                            first = false

                        } else {

                            mergeCmd += "more +1 ${nodeLabel}.jtl >> merged_results.jtl\n"
                        }
                    }

                    echo mergeCmd

                    bat mergeCmd
                }

                bat '''
                @echo off

                if exist HTMLReport rmdir /s /q HTMLReport

                jmeter -g merged_results.jtl -o HTMLReport
                '''
            }
        }

        stage('Archive Report') {

            agent any

            steps {

                archiveArtifacts artifacts: 'HTMLReport/**',
                                 fingerprint: true

                archiveArtifacts artifacts: '*.jtl',
                                 fingerprint: true
            }
        }
    }

    post {

        always {

            echo "Pipeline Execution Completed"
        }

        success {

            echo "Distributed JMeter Test Completed Successfully"
        }

        failure {

            echo "Distributed JMeter Test Failed"
        }
    }
}