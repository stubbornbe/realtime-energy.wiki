# Intro

If you want some long term logging of your solar panel yield and electricity usage/injection, you could read out the json files created in [Set up P1 poller for electricity meter](https://github.com/stubbornbe/realtime-energy/wiki/Set-up-P1-poller-for-electricity-meter) and [Set up poller for SMA](https://github.com/stubbornbe/realtime-energy/wiki/Set-up-poller-for-SMA) on a regular base with a logger application like Cacti. This software will generate a graph over time. It's a basic RRD graph, nothing sexy, but it does the job.

## Install packages

To get the long term logging going, we'll need Cacti:

    apt install cacti

Follow the setup wizard and connect to the Cacti website.

## Put files in place

Copy the scripts [ss_convSunny2cacti.php](https://github.com/stubbornbe/realtime-energy/blob/main/cacti/ss_convSunny2cacti.php) and [ss_convTeller2cacti.php](https://github.com/stubbornbe/realtime-energy/blob/main/cacti/ss_convTeller2cacti.php) to the Cacti scripts dir:
`/usr/share/cacti/site/scripts`

## Configure Cacti to generate graphs
### Create the Data inputs for electrical meter
- Click in the left menu on Data Collection -> Data Input Methods
- Click the add (+) button in the top right corner
- Enter a name for your script, select input type Script Server and enter `<path_cacti>/scripts/ss_convTeller2cacti.php ss_getTellerData` as input string, finish by clicking Create:

![image](https://github.com/user-attachments/assets/a73ce513-ec16-49e8-a9a0-d565bd01dd90)

- Add a first output field by clicking the + sign in the Output Fields table header
- Enter for Field [Output Field opbrengst]: opbrengst
- Choose a friendly name for this field: Opbrengst (Is Yield in Dutch)
- Leave Update RRDfile enabled and click save

- Add a second output field by clicking the + sign in the Output Fields table header
- Enter for Field [Output Field verbruik]: verbruik
- Choose a friendly name for this field: Verbruik (Is consumption in Dutch)
- Leave Update RRDfile enabled and click save

![image](https://github.com/user-attachments/assets/6f1476c9-5c34-40db-8f37-8ecdae096226)

- Click save

### Create the Data inputs for SMA box
- Click in the left menu on Data Collection -> Data Input Methods
- Click the add (+) button in the top right corner
- Enter a name for your script, select input type Script Server and enter `<path_cacti>/scripts/ss_convSunny2cacti.php ss_getSunnyData` as input string, finish by clicking Create:

![image](https://github.com/user-attachments/assets/3212445e-9d4b-4b4f-bf0a-2019e1b4351e)

- Add an output field by clicking the + sign in the Output Fields table header
- Enter for Field [Output Field opbrengst]: opbrengst
- Choose a friendly name for this field: Opbrengst zonnepanelen (Is Yield solar panels in Dutch)
- Leave Update RRDfile enabled and click save

![image](https://github.com/user-attachments/assets/5c9d193c-0e5d-460f-b15b-b669c27abb28)

- click save

## Create Data sources

Click in the right menu on Templates -> Data Source
Create a Data source for every output field you've created in the previous step, by clicking the + sign in the top right corner. Here the 3 screenshots:

![image](https://github.com/user-attachments/assets/7ad515a6-e242-40e3-8663-c5f6822c9b6b)

You can set the max possible value to have less lost space in the graph

![image](https://github.com/user-attachments/assets/1570feee-1493-4b86-88a2-d50d19491d5f)

![image](https://github.com/user-attachments/assets/712bf2b8-6676-41e1-a90c-c06e145d2da0)

## Create the graph template

Click in the right menu on Templates -> Graph
Create a new graph template by clicking  the + sign in the top right corner

