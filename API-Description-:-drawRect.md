> **Function Description:**
    This function is used to draw rectangle element, both filled or outline, has rounded corners or not.

***
> **Function Definition:**
````
    void drawRect(GRect parm_Rect, GraphicsAttribute parm_graphics, GLint GroupID)
````
***
> Function Parameters:
  * **Rect** parm_Rect
````
typedef struct
{
	Vertex s_origin;
	GLfloat f_width;
	GLfloat f_height;
	GLfloat f_orientation;
	Bool b_filled;
	Bool b_corner;
	GLfloat f_radius;
}GRect;

````
* **GraphicsAttribute** parm_graphics
(follows parameter listed is avaiable for rect )
````
typedef struct {
	GLint i_fillColor;
	GLint i_lineTransparency;
	GLint i_lineColor;
	GLint i_lineWidth;
	GLint i_lineStipple;
	Bool b_Halo;
	GLint i_ColorHalo;
} GraphicsAttribute;
````
* **GLint** GroupID
````
resvered
````

***

* **Issue waited for solve**
1. The line stipple for rect has not implented, now only solid line is available.


