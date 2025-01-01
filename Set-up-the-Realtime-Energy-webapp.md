# Intro

If you have successfully set up the [services to dump your electrical meter data](https://github.com/stubbornbe/realtime-energy/wiki/Set-up-P1-poller-for-electricity-meter) and [SMA data](https://github.com/stubbornbe/realtime-energy/wiki/Set-up-poller-for-SMA) to json, the setup of the webapp is pretty straightforward.

## Put files in place

Put the contents of the [realtime-energy folder](https://github.com/stubbornbe/realtime-energy/tree/main/realtime-energy) in your webserver dir.

## Configure the webpage

Op the config.php file in your favorite editor and set up the $url, $title, $lang, $path_to_SMA_json and $path_to_EnergyMeter_json variables to fit your configuration:

    $url="http://energy.daxus.local";
    $title="Realtime energy viewer";
    $lang='EN'; // EN or NL
    
    $path_to_SMA_json="/usr/share/sunnypoller/sunnydata.json";
    $path_to_EnergyMeter_json="/usr/share/tellerpoller/tellerdata.json";

Save the changes and you're all set to go.
In my example I can start using the webapp by surfing to http://energy.daxus.local