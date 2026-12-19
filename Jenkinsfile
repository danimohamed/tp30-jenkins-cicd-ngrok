properties([
    disableConcurrentBuilds(),
    pipelineTriggers([githubPush()])
])

node {
    timeout(time: 15, unit: 'MINUTES') {
        stage('Git Clone') {
            checkout scm
        }

        dir('POV-JAVA') {
            stage('Build') {
                sh 'mvn -B -ntp clean package'
            }

            stage('Create Docker Image') {
                sh '''
                    runtime=eclipse-temurin:17-jre
                    if ! docker image inspect "$runtime" >/dev/null 2>&1 && docker image inspect eclipse-temurin:21-jre-jammy >/dev/null 2>&1; then
                        runtime=eclipse-temurin:21-jre-jammy
                    fi
                    docker build --build-arg JAVA_RUNTIME="$runtime" -t "tp30/pos:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Run') {
            sh '''
                if docker container inspect tp30-pos >/dev/null 2>&1; then
                    test "$(docker inspect -f '{{index .Config.Labels "lab"}}' tp30-pos)" = tp30
                    docker rm -f tp30-pos
                fi
                docker run -d --restart unless-stopped --label lab=tp30 --name tp30-pos \\
                    -p 127.0.0.1:8585:8282 "tp30/pos:$BUILD_NUMBER"
            '''
        }

        stage('Smoke Test') {
            sh 'docker run --rm --network container:tp30-pos curlimages/curl:latest --retry 15 --retry-connrefused --retry-delay 1 -fsS http://127.0.0.1:8282/'
        }
    }
}
