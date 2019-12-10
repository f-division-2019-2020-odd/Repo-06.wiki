### **BUILDING PHASE**

 Name of the sub-system= **STORAGE UNIT**

 **Fabrication plan**

It involves three containers i.e. 2 for spices and 1 for snacks. They are connected to PVC pipes 

 **Interaction aspect details**

|Interactions|Mixing|Dispension|
|----|----|----|
|Energy|Yes|No|
|Data|Yes|No|
|Material|Yes|No|
|Spatial|Yes|No|

 **Program**

#include <Servo.h>

Servo myservo; 


int pos = 0;    
void setup() {
  myservo.attach(9);  
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) { 
   
    myservo.write(pos);             
    delay(15);                      
  }
  for (pos = 180; pos >= 0; pos -= 1) { 
    myservo.write(pos);              
    delay(15);                       
  }
}

**Image**

![Su](https://github.com/f-division-2019-2020-odd/Repo-06/blob/master/su.jpeg)

### **TESTING PHASE**

**Functionality test report**

According to our storage function the snack must be stored properly in the container and it shoulkd dispense using servo motor and hence it is functioning accordingly.

**Integration test results**

When Sprint 1 and Sprint 2 were integrated the machine was able to work properly. The container stored the snack as well as it dispensed the snacks into the mixing container at an exact point without spilling the snack.

**Performance test results**

When we put the peas and spices in the storage it was able to dispense using servo and slant area into the exact container where DC motor was connected and used to mix it which blended the snacks and spices properly.