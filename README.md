[yılan.py](https://github.com/user-attachments/files/24174739/yilan.py)[Uploadimport turtle
import random
ekran=turtle.Screen()
ekran.bgcolor("green")
ekran.setup(600,600)
kalem=turtle.Turtle()
kalem.color("white")
kalem.pensize(20)
kalem.shape("square")
kalem.up()
kalem.yon="dur"
ekran.tracer(0)

yem=turtle.Turtle()
yem.goto(0,100)
yem.up()
yem.down()
yem.color("red")
yem.pensize(10)
yem.shape("circle")

def yukari(x,y):
    if kalem.yon!="down":
        kalem.yon="Up"
def alt(x,y):
    if kalem.yon!="Up":
        kalem.yon="down"
def right(x,y):
    if kalem.yon!="left":
        kalem.yon="right"
def left(x,y):
    if kalem.yon!="right":
        kalem.yon="left"

def hareket ():
    x=kalem.xcor()
    y=kalem.ycor()
    if kalem.yon=="up":
        kalem.goto(x,y+10)
    if kalem.yon == "down":
        kalem.goto(x, y + 10)
    if kalem.yon == "right":
        kalem.goto(x, y + 10)
    if kalem.yon == "left":
        kalem.goto(x, y + 10)
###puan=0
def oyun():
    hareket ()
    if kalem.distance(yem)<28:
        x=random.randit(0,300)
        y=random.randit(-300,0)
        yem.up()
        yem.goto(x,y)
        yem.down()
       ### puan=+10
    ekran.update()
    ekran.ontimer(oyun,100)
oyun ()
ekran.listen()
ekran.onkeypress(yukari,"Up")
ekran.onkeypress(alt,"Down")
ekran.onkeypress(right,"Right")
ekran.onkeypress(left,"Left")



turtle.done()
ing yılan.py…]()
