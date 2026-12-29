pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 60, unit: 'MINUTES')
        timestamps()
    }

    environment {
        IMAGE_NAME = 'wosyh18/mirizoom-backend'
        REPOSITORY_URL = 'https://github.com/MiriZoom-Refactoring/backend.git'
        BUILDX_CONFIG = "${JENKINS_HOME}/.buildx"
        BUILDER_NAME = 'mirizoom'
    }

    parameters {
        booleanParam(
            name: 'DEPLOY_EC2',
            defaultValue: false,
            description: '기존 EC2(Docker Compose)에도 배포'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    // Jenkins를 새로 만들어 빌드 번호가 1로 돌아가도 기존 태그를 덮어쓰지 않습니다.
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()}"
                }
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    set -eu

                    docker --version
                    test -f Dockerfile
                    test -f gradlew
                    test -f settings.gradle

                    echo "Repository: ${REPOSITORY_URL}"
                    echo "Commit: $(git rev-parse HEAD)"
                    echo "Image: ${IMAGE_NAME}:${IMAGE_TAG}"
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -eu

                    chmod +x gradlew
                    ./gradlew test --no-daemon --max-workers=1 -Dorg.gradle.parallel=false '-Dorg.gradle.jvmargs=-Xms128m -Xmx512m -XX:MaxMetaspaceSize=256m -Dfile.encoding=UTF-8'
                '''
            }
        }

        stage('Prepare Builder') {
            steps {
                sh '''
                    set -eu

                    # EC2(x86)에서 arm64 이미지를 빌드하기 위한 에뮬레이터. 재부팅하면 사라져 매번 등록합니다.
                    docker run --privileged --rm tonistiigi/binfmt --install arm64

                    docker buildx inspect "${BUILDER_NAME}" >/dev/null 2>&1 ||
                        docker buildx create --name "${BUILDER_NAME}" --driver docker-container
                    docker buildx inspect --bootstrap "${BUILDER_NAME}"
                '''
            }
        }

        stage('Build and Push Multi-Arch Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu

                        # 빌드 컨텍스트 밖에 두어 로그인 정보가 이미지에 들어가지 않게 합니다.
                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "${DOCKER_CONFIG}"' EXIT

                        echo "${DOCKERHUB_TOKEN}" |
                            docker login \
                                --username "${DOCKERHUB_USERNAME}" \
                                --password-stdin

                        docker buildx build \
                            --builder "${BUILDER_NAME}" \
                            --platform linux/amd64,linux/arm64 \
                            --pull \
                            --tag "${IMAGE_NAME}:${IMAGE_TAG}" \
                            --tag "${IMAGE_NAME}:latest" \
                            --push \
                            .
                    '''
                }
            }
        }

        stage('Trigger EC2 Deploy') {
            when {
                expression { params.DEPLOY_EC2 }
            }
            steps {
                build(
                    job: 'mirizoom-deploy',
                    wait: false,
                    propagate: false,
                    parameters: [
                        string(name: 'SERVICE', value: 'backend'),
                        string(name: 'IMAGE_TAG', value: "${IMAGE_TAG}")
                    ]
                )
            }
        }
    }

    post {
        success {
            echo "Backend 이미지 Push 완료: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo 'Backend CI/CD 파이프라인 실행 중 실패했습니다.'
        }

        always {
            sh '''
                docker buildx prune --builder "${BUILDER_NAME}" --force --keep-storage 4GB >/dev/null 2>&1 || true
            '''

            deleteDir()
        }
    }
}
