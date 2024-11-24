### Introduction

This has been a consideration for a long while for me on my loft layout. This will eliminate the need to setup every turnout before using it within JMRI. The sketch is my first attempt at solving this problem.

### Setup

In JMRI you will need to setup 4 sensors which will be internal sensors so no actual sensors required.

#### Internal sensors

![Screenshot 2024-11-24 114302](https://github.com/user-attachments/assets/f0742ba4-14df-46ca-a35d-463929c6cce4)

#### Actual Light Table

You will need to setup 4 light outputs associated with this node, they will use the following JMRI hardware address 3002 to 3005

![Screenshot 2024-11-24 114325](https://github.com/user-attachments/assets/af83d63e-0186-421e-a240-629b6329f2aa)

They need to have a few setting to be done. So they need a light controller added. in this case a timed on.

![Screenshot 2024-11-24 114347](https://github.com/user-attachments/assets/a52854e0-378a-45f9-8c8f-d5eb8e8fd234)

This needs the value for a on time added, I have found 25 milliseconds work ok for now.

![Screenshot 2024-11-24 114419](https://github.com/user-attachments/assets/c34221f6-d1f6-4cf1-9be8-e4344984aea0)


