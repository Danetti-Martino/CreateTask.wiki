from Tkinter import *
import random

class q1:
    

    
    def ques1():
        question = "Which of these animals can fly: a frog, a dog, a duck, or none?"
        return question

    def b1cmd():
        print "Wrong! -1 Life!"
        #c.delete(ALL) # remove all items
    
    def b2cmd():
        print "Wrong! Game Over!"
        #c.delete(ALL) # remove all items

    def b3cmd():
        print "Correct! Keep going!"
        #c.delete(ALL) # remove all items
       
    def b4cmd(root):
        print "Wrong! -1 Life!"

    def close_window (root): 
        root.destroy()
        #c.delete(ALL) # remove all items
    # def q2():
    # c2_answer = "102"
    # question = "How many floors are on the empire state building?"
    # def q3():
    # c3_answer = "Mount Everest"
    # question = "What is the tallest mountain on Earth?"
    # def q4():
    # c4_answer = "Feburary 19"
    # question = "What day is presidents day?"
    #def q5():
    #c_answer = "Bird"
    #question = "Which of these animals fly?"
    #gui interface
    root = Tk()
    
    c = Label(root, text=ques1())
    c.pack()
    
#################################################################################################
    b1 = Button(root, text="A Frog", font="Arial 12 bold italic", activebackground=
        "red", width=20, height=5, command=close_window)
    b1.pack()
    #################################################################################################

        
    b2 = Button(text="A Dog", font="Arial 12 bold italic", activebackground=
        "red", width=20, height=5, command=b2cmd)
    b2.pack()
    #####################################################################################################

    b3 = Button(text="A Duck", font="Arial 12 bold italic", activebackground=
        "green", width=20, height=5, command=b3cmd)
    b3.pack()
    ####################################################################################################

    b4 = Button(text="None", font="Arial 12 bold italic", activebackground=
        "red", width=20, height=5, command=b4cmd)
    b4.pack()
    ###########################################################################################################
    
    
    root.mainloop()
    
    
