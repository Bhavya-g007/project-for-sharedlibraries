@Library('sharedlibrary')_

pipeline {
    environment {
        ecrRegistry = "891377042259.dkr.ecr.ap-south-1.amazonaws.com"
        backendImage = "${ecrRegistry}/backend"
        frontendImage = "${ecrRegistry}/frontend"
        modelImage = "${ecrRegistry}/model"
        branchName = "test"
        imageVersion = "1"
        dockerTag = "${branchName}-${imageVersion}-${env.BUILD_NUMBER}"
        gitRepoURL = "https://github.com/artisantek/may2025-project.git"
    }
    agent any
    stages {
        stage('Git Checkout') {
            steps {
                gitCheckout("$gitRepoURL", "$branchName", "githubCred")
            }
        }


        stage('Docker Build') {
            parallel {
                stage('Build Backend') {
                    steps {
                        dir('movie-analyzer-app/backend') {
                            dockerImageBuild('$backendImage', '$dockerTag')
                        }
                    }
                }
                stage('Build Frontend') {
                    steps {
                        dir('movie-analyzer-app/frontend') {
                            dockerImageBuild('$frontendImage', '$dockerTag')
                        }
                    }
                }
                stage('Build Model') {
                    steps {
                        dir('movie-analyzer-app/model') {
                            dockerImageBuild('$modelImage', '$dockerTag')
                        }
                    }
                }
            }
        }

        stage('Docker Push') {
            parallel {
                stage('Push Backend') {
                    steps {
                        dockerECRImagePush('$backendImage', '$dockerTag', 'ap-south-1')
                    }
                }
                stage('Push Frontend') {
                    steps {
                        dockerECRImagePush('$frontendImage', '$dockerTag', 'ap-south-1')
                    }
                }
                stage('Push Model') {
                    steps {
                        dockerECRImagePush('$modelImage', '$dockerTag', 'ap-south-1')
                    }
                }
            }
        }

        stage('Update Helm Values') {
            steps {
                dir('helm') {
                    sh """
                        sed -i 's|__BACKEND_IMAGE_REPOSITORY__|${backendImage}|g' values.yaml
                        sed -i 's|__FRONTEND_IMAGE_REPOSITORY__|${frontendImage}|g' values.yaml
                        sed -i 's|__MODEL_IMAGE_REPOSITORY__|${modelImage}|g' values.yaml
                        sed -i 's|__BACKEND_IMAGE_TAG__|${dockerTag}|g' values.yaml
                        sed -i 's|__FRONTEND_IMAGE_TAG__|${dockerTag}|g' values.yaml
                        sed -i 's|__MODEL_IMAGE_TAG__|${dockerTag}|g' values.yaml
                    """
                }
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                kubernetesEKSHelmDeploySimple('movie-analyzer', 'test')
            }
        }

    }
}
