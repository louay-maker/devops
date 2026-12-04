pipeline {
    agent any

    environment {
        DOCKERHUB_USER = "louay181003"
        IMAGE_NAME     = "backend-app"
        IMAGE_TAG      = "latest"
        FULL_IMAGE     = "${DOCKERHUB_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
        DOCKER_CREDS   = "dockerhub-creds"
        NETWORK_NAME   = "spring-mysql-net"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw && ./mvnw clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${FULL_IMAGE} ./backend"
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDS}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${FULL_IMAGE}
                        docker logout
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network inspect ${NETWORK_NAME} >/dev/null 2>&1 || docker network create ${NETWORK_NAME}

                    if [ "$(docker ps -aq -f name=^/mysql$)" ]; then
                        docker rm -f mysql
                    fi

                    docker run -d \
                        --name mysql \
                        --network ${NETWORK_NAME} \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=gestion_projets_db \
                        -p 3307:3306 \
                        mysql:8.0

                    echo "Attente du démarrage de MySQL..."
                    sleep 15
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    if [ "$(docker ps -aq -f name=^/backend-app$)" ]; then
                        docker stop backend-app || true
                        docker rm backend-app || true
                    fi

                    docker pull ${FULL_IMAGE}

                    docker run -d \
                        --name backend-app \
                        --network ${NETWORK_NAME} \
                        -p 8085:8080 \
                        -e SPRING_DATASOURCE_URL=""jdbc:mysql://mysql:3306/gestion_projets_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true"" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        ${FULL_IMAGE}
                '''
            }
        }

        stage('Vérification avec logs') {
            steps {
                sh '''
                    sleep 10
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }
}
