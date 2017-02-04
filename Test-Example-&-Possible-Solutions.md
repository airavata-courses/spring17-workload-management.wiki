# A simple test example for design discussions

On the face of it, any discussion on workload distribution between micro-services resonates with the topic of micro-services communication. There does exist some sort of correlation between micro-services communication and it’s impact on how that micro-services perform the work/task assigned under those circumstances. The goal is to make sure we have maximum independence between micro-services, and investigate the workflow pattern in which these micro-services will operate such that we can find the right balance between availability & consistency. 

Again, from our preliminary analysis we can assert that these solutions may not be generic and the specific use-case will have a big decisive role. To fuel our analysis on the right design, we need an example, on which we can base our discussions. Say we have the following 4 micro-services, which each perform a specific task as mentioned in the box.

## Test example: 4 micro-services

![test example for discussing workload management](https://iu.box.com/shared/static/liwczahloyyypvckqyywrlyynmbg45ju.png)

## Possible design solutions

As of now the options we are exploring are:
1. A state-full design (synchronous/asynchronous)
2. A state-less design (asynchronous)

## A state-full design for workload distribution

## A state-less design for workload distribution




