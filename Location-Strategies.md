When developing a location-aware application for Android, you can utilize GPS and Android's Network Location Provider to acquire the user location. 

Although **GPS** is most accurate, it only works outdoors, it quickly consumes battery power, and doesn't return the location as quickly as users want. 

Android's **Network Location Provider** determines user location using cell tower and Wi-Fi signals, providing location information in a way that works indoors and outdoors, responds faster, and uses less battery power. 

To obtain the user location in your application, you can use both GPS and the Network Location Provider, or just one.