# OOP-synthesis-
appending, iterations to synthesize
file:
Toyota, Cross, 32467, 260
Renault, Kwid, 24569, 220

# create class and variables, also define the variables  
Class car :

          def __innit__(self, make, model, plate, top_speed)
          self.make = make
          self.model = model
          self.plate = plate
          self.top_speed = top_speed 
# we have defined our variables and our conatructor has been created
# our next step is to open our file and read it. 

cars[]
with open("input.txt", "r")

    for lines in file 
# strip and split 
    temp = lines.strip()
    temp = lines.split()
# append and create car object 
   cars.append(car(temp[0], temp[1], temp[2], temp[3]))
# we can now iterate however we want to find specific characteristics for example: 
   print(cars[0].make] 
# another example :
   print(cars{3].plate)

for idx in range(len(cars))
    print(cars[idx].make))
