## project URL
[DragControl project](https://www.nuget.org/packages/DragControl/)

# code exemple
This code shows you how to easily use DragControl, launches an event when it reaches the edge of the 
screen - or another control, and an event when free.

````c#
using DragControlNamespace;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
        DragControl drag;
        private void Form1_Load(object sender, EventArgs e)
        {
            drag = new DragControl(this, button1);//control to drag
            drag.Finished += On_Stop;//Add an event when a control has reached the end
            drag.Free += On_Free;//Add an event when a control free
            drag.DragToCornersWithoutDragOnControls();
        }
        private void On_Stop(object sender, EventArgs e)
        {
            label1.Text = "Free";
            drag.AllowDrag = false;
        }
        private void On_Free(object sender, EventArgs e)
        {
            label1.Text = "Free";
        }
    }
}
````
There are also other options in this class - you can exclude a specific type of controls, 
or a number of specific controls, as in this example
````c#
  drag = new DragControl(this, button1,typeof(PictureBox));//This type is not included in events
````

Here you can get to the name of the control you reached with the control you set
````c#
 label1.Text = drag.GetStopControlName;
````
You can also check with a specific location on the screen containing controls
````c#
 bool location_free= drag.IsLocationFree(new Point(0,0));
````




# This package also contains another class called "Movment"

````c#
        Movment movement;
        private void button1_Click(object sender, EventArgs e)
        {
            movement = new Movment(button1);
            movement.Speed = 2;
            movement.SetDiraction = Movment.Diraction.Down;
            movement.Start();
        }
````