# Practice Module — Deploy your code on a Docker Container using Jenkins on AWS

A hands-on lab to reproduce the README's pipeline: a Jenkins server on one EC2 instance builds the `hello-world` Maven WAR and ships it via SSH to a second EC2 instance, where Jenkins triggers `docker build`/`docker run` to deploy it inside a customized Tomcat container.

## Prerequisites

- AWS account, permissions for EC2 + Security Groups
- Two EC2 instances (both `t2.micro` works for a lab): one for Jenkins, one as the Docker host
- An SSH key pair for both instances
- Familiarity with basic Linux administration

## Part A — Build the app locally first

1. `cd hello-world`
2. Confirm the multi-module layout: root `pom.xml` (packaging `pom`) with `server` (jar) and `webapp` (war) modules.
3. `mvn -pl webapp -am clean package` — confirm it produces `webapp/target/webapp.war`.
4. `mvn -pl server -am test` — run the `server` module's JUnit/Mockito tests and read `TestGreeter.java` to see what's covered.

**Checkpoint:** you have a `webapp.war` file and know the tests pass before any AWS/Jenkins involvement.

## Part B — Stand up the Jenkins server

1. Launch an EC2 instance (Amazon Linux), open inbound 22 (your IP only) and 8080 (Jenkins UI) in its Security Group.
2. Install Java 11, then Jenkins from `pkg.jenkins.io/redhat-stable`, then `systemctl enable --now jenkins`.
3. Unlock Jenkins with `/var/lib/jenkins/secrets/initialAdminPassword`, install the suggested plugins plus **GitHub Integration**, **Maven Integration**, and **Publish Over SSH**.
4. Under *Manage Jenkins → Global Tool Configuration*, register your Git and Maven install paths.

**Checkpoint:** a Freestyle job that just runs `mvn -pl webapp -am clean package` against your fork succeeds and archives `webapp/target/webapp.war` as a build artifact.

## Part C — Stand up the Docker host and harden the Tomcat image

1. Launch a second EC2 instance, install Docker, `systemctl enable --now docker`.
2. Open port range 8081-9000 in its Security Group (matches the README's demo range — narrow this in a real deployment to only the ports you actually use).
3. Confirm the base-image bug the README walks through: `docker run -d --name tomcat-test -p 8081:8080 tomcat` then browse port 8081 — you'll see a 404 because `webapps/` is empty (`webapps.dist/` holds the real files).
4. Build the fix as a real Dockerfile (already in this repo at `hello-world/Dockerfile`):
   ```dockerfile
   FROM tomcat:latest
   RUN cp -R /usr/local/tomcat/webapps.dist/* /usr/local/tomcat/webapps
   COPY ./*.war /usr/local/tomcat/webapps
   ```
5. `useradd dockeradmin && usermod -aG docker dockeradmin`, enable password auth in `/etc/ssh/sshd_config`, `systemctl reload sshd`.

**Checkpoint:** `docker build -t tomcatserver .` followed by `docker run -d --name tomcat-server -p 8085:8080 tomcatserver` serves Tomcat's default page on port 8085 without the webapps 404.

## Part D — Wire Jenkins to the Docker host and automate deployment

1. In Jenkins, add the Docker host under *Manage Jenkins → Configure System → Publish over SSH* using the `dockeradmin` credentials.
2. Create `/opt/docker` on the Docker host, `chown -R dockeradmin:dockeradmin /opt/docker`, and copy `hello-world/Dockerfile` there.
3. In your Jenkins job's post-build step, select **Send files or execute commands over SSH**, set the remote directory to `/opt/docker`, and set "Source files" to the built WAR (`webapp/target/*.war`).
4. Add the exec command that builds and (re)runs the container:
   ```bash
   cd /opt/docker
   docker rm -f registerapp 2>/dev/null || true
   docker build -t regapp:v1 .
   docker run -d --name registerapp -p 8087:8080 regapp:v1
   ```
5. Enable Poll SCM (or a GitHub webhook) on the job so a commit to the repo triggers the whole chain.

**Checkpoint:** push a trivial change (e.g., edit `index.jsp`), watch the Jenkins job fire automatically, and confirm the new container is serving the change on `http://<docker-host>:8087/webapp/`.

## Clean up

1. `docker rm -f registerapp tomcat-server tomcat-test` on the Docker host (stops and removes all lab containers)
2. `docker image rm regapp:v1 tomcatserver tomcat` to reclaim disk space
3. Remove the `dockeradmin` user if created solely for this lab (`userdel -r dockeradmin`)
4. Uninstall/stop Jenkins (`systemctl disable --now jenkins`) or simply terminate the Jenkins EC2 instance
5. Terminate both EC2 instances from the AWS Console
6. Delete the Security Groups created for this lab once both instances are gone
7. Release any Elastic IPs you allocated

## Review Questions

1. The Dockerfile pins `FROM tomcat:latest`. What breaks in a real CI/CD pipeline when the upstream `latest` tag moves to a new Tomcat major version between builds, and how would you fix the Dockerfile to prevent it?
2. The README enables SSH **password authentication** for the `dockeradmin` user specifically so Jenkins' "Publish Over SSH" plugin can reach the Docker host — the README itself calls this "not best practice." What's the concrete risk, and what would you use instead (consider SSH key-based auth stored as a Jenkins credential)?
3. Why does the customized Dockerfile need to `cp -R webapps.dist/* webapps` at build time instead of just relying on the stock `tomcat:latest` image? What Tomcat packaging decision causes this quirk?
4. This pipeline does a raw `docker run` on the same host and port every time, with no health check and no rollback step if the new container crashes on startup. What's the actual failure mode a bad deploy causes here, and how does that compare to the rolling-update strategy defined in `regapp-deploy.yml` (which this pipeline doesn't use)?
5. The Jenkins server and Docker host are two separate EC2 instances communicating over SSH on the same subnet using **private** IPs. Why is that a better security posture than having Jenkins SSH to the Docker host over its public IP?
6. If you wanted zero-downtime redeploys instead of `docker rm -f` + `docker run`, what's the minimal change to the exec command (hint: a second container + port swap, or moving this workload onto the `regapp-deploy.yml`/`regapp-service.yml` Kubernetes manifests already sitting in this repo)?
