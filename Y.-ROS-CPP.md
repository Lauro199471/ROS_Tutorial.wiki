# Publishing
After the advertise function use sleep to make sure that all existing subscribers can subscribe before you start publishing messages. 

ex:

`ros::Publisher chatter_pub = n.advertise<std_msgs::String>("chatter", 1000);`

`sleep(1);`