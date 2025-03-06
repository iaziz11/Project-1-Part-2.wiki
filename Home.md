# Project-1-Part-2

CS 651 Project 1 Part 2 Group 3<br />
http://ec2-98-82-2-34.compute-1.amazonaws.com/

YouTube Video Link: https://youtu.be/Ki_fxb_VrNk<br />
Special Issues Part 1 and 2:
[Special Issues #1 and #2 Part 2.pdf](https://github.com/user-attachments/files/19100666/Special.Issues.1.and.2.Part.2.pdf)


## To build Docker container

Build:<br />
`docker build -t project1part2group3 .` <br />
Tag: <br />
`docker tag project1part2group3 iaziz11/project1part2group3`<br />
Login:<br />
`docker login`<br />
Push:<br />
`docker push iaziz11/project1part2group3:latest`<br />

![docker_image](https://github.com/user-attachments/assets/b29c2ba0-b0ca-4502-bf63-d4ad31c50e55)

## EC2 Instance
![ec2](https://github.com/user-attachments/assets/e050850c-1fb1-449d-ade2-56c5cd6c8ddc)

## Pull and run Docker container from EC2 console

Pull:<br />
`docker pull iaziz11/project1part2group3:latest`<br />

Run:<br />
`docker run -d -p 80:80 iaziz11/project1part2group3:latest`<br />

![website](https://github.com/user-attachments/assets/efa53603-66cc-47c8-8356-e25d60509862)

