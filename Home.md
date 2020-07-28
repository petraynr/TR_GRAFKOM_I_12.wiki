Welcome to the TR_GRAFKOM_I_12 wiki!
#include<windows.h>
#ifdef __APPLE__
#include <GLUT/glut.h>
#else
#include <GL/glut.h>
#endif
#include <math.h>
#include <stdlib.h>

void init(void);
void tampil(void);
void keyboard(unsigned char, int, int);
void mouse (int button, int state, int x,int y);
void ukuran(int, int);
void mouseMotion(int x, int y);

float xrot = 0.0f;
float yrot = 0.0f;
float xdiff = 0.0f;
float ydiff = 0.0f;
bool mouseDown = false;

int is_depth;
int d = -5;
int p1 = 0, q1 = 0, angle = 0, s1 = 0;
float angleX = 0.0f, angleY = 0.0f, angleZ = 0.0f;
float scaleX = 1, scaleY = 1, scaleZ = 1;


int main(int argc, char** argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(800, 600);
    glutInitWindowPosition(50, 80);
    glutCreateWindow(" Petra Yanuar - 672018050 ");
    init();
    glutDisplayFunc(tampil);
    glutReshapeFunc(ukuran);

    glutMouseFunc(mouse);
    glutMotionFunc(mouseMotion);
    glutKeyboardFunc(keyboard);

    glutIdleFunc(tampil);
    glutMainLoop();
    return 0;
}

void init(void)
{
    glClearColor(0.0, 0.7, 1.0, 0.0);
    glEnable(GL_COLOR_MATERIAL);
    glEnable(GL_LIGHT0);
    glEnable(GL_DEPTH_TEST);
    is_depth =1;
    glMatrixMode(GL_MODELVIEW);
    glPointSize(9.0);
    glLineWidth(6.0f);
    //glViewport(5,5, 790,590); //di MINIMIZE FULL
    glViewport(5, 5, 1360, 690); //di MAXIMIZE FULL

}

//MANGGIL Matahari
void ngon(int n, float cx, float cy, float radius, float rotAngle)
{
    double angle, angleInc;
    int k;
    if(n<3) return;
    angle=rotAngle*3.14159265/180;
    angleInc=2*3.14159265/n;

    glVertex2f(radius*cos(angle)+cy, radius*sin(angle)+cy);
    for(k=0;k<n;k++){
        angle+=angleInc;
        glVertex2f(radius*cos(angle)+cy, radius*sin(angle)+cy);
    }
}

void tampil(void)
{
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
        glLoadIdentity();
        glTranslatef(angleX, angleY, d);
        glRotatef(angle, p1, q1, s1);
        glScalef(scaleX, scaleY, scaleZ);

        gluLookAt(0.0f,0.0f,3.0f,0.0f,0.0f,0.0f,0.0f,1.0f,0.0f); // untuk mengatur penglihatan mata/objek
        glRotatef(xrot, 1.0f,0.0f,0.0f);
        glRotatef(yrot, 0.0f, 1.0f,0.0f);
        glPushMatrix();

    //gedung 2 (KANAN)
    //depan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(85.0, -45.0, 90.0);
    glVertex3f(85.0, 160.0, 90.0);
    glVertex3f(180.0, 160.0, 90.0);
    glVertex3f(180.0, -45.0, 90.0);
    glEnd();

    //belakang
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(85.0, -45.0, -90.0);
    glVertex3f(85.0, 160.0, -90.0);
    glVertex3f(180.0, 160.0, -90.0);
    glVertex3f(180.0, -45.0, -90.0);
    glEnd();

    // Kiri
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(85.0, -45.0, -90.0);
    glVertex3f(85.0, 160.0, -90.0);
    glVertex3f(85.0, 160.0, 90.0);
    glVertex3f(85.0, -45.0, 90.0);
    glEnd();

    //Kanan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(180.0, -45.0, -90.0);
    glVertex3f(180.0, 160.0, -90.0);
    glVertex3f(180.0, 160.0, 90.0);
    glVertex3f(180.0, -45.0, 90.0);
    glEnd();

    //ATAP GEDUNG
    glBegin(GL_QUADS);
    glColor3f(0.9, 0.9, 0.9);
    glVertex3f(85.0, 160.0, 90.0);
    glVertex3f(85.0, 160.0, -90.0);
    glVertex3f(180.0, 160.0, -90.0);
    glVertex3f(180.0, 160.0, 90.0);
    glEnd();


    //GARIS KANAN DEPAN
    glBegin(GL_LINES);
    glColor3f(0.0f,0.0f,0.0f);
    glVertex3f(85.0, -45.0, 90.0);
    glVertex3f(85.0, 160.0, 90.0);
    glEnd();

    //GARIS  KANAN Belakang
    glBegin(GL_LINES);
    glColor3f(0.0f,0.0f,0.0f);
    glVertex3f(85.0, -45.0, -90.0);
    glVertex3f(85.0, 160.0, -90.0);
    glEnd();

    //////////////////////////////////////////////////////////
    //Gedung 3 (KIRI)
    //depan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, -45.0, 90.0);
    glVertex3f(-85.0, 160.0, 90.0);
    glVertex3f(-180.0, 160.0, 90.0);
    glVertex3f(-180.0, -45.0, 90.0);
    glEnd();

    //belakang
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, -45.0, -90.0);
    glVertex3f(-85.0, 160.0, -90.0);
    glVertex3f(-180.0, 160.0, -90.0);
    glVertex3f(-180.0, -45.0, -90.0);
    glEnd();

    // Kanan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, -45.0, -90.0);
    glVertex3f(-85.0, 160.0, -90.0);
    glVertex3f(-85.0, 160.0, 90.0);
    glVertex3f(-85.0, -45.0, 90.0);
    glEnd();

    //Kiri
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-180.0, -45.0, -90.0);
    glVertex3f(-180.0, 160.0, -90.0);
    glVertex3f(-180.0, 160.0, 90.0);
    glVertex3f(-180.0, -45.0, 90.0);
    glEnd();

    //ATAP GEDUNG
    glBegin(GL_QUADS);
    glColor3f(0.9, 0.9, 0.9);
    glVertex3f(-85.0, 160.0, 90.0);
    glVertex3f(-85.0, 160.0, -90.0);
    glVertex3f(-180.0, 160.0, -90.0);
    glVertex3f(-180.0, 160.0, 90.0);
    glEnd();

    //GARIS KIRI DEPAN
    glBegin(GL_LINES);
    glColor3f(0.0f,0.0f,0.0f);
    glVertex3f(-85.0, -45.0, 90.0);
    glVertex3f(-85.0, 160.0, 90.0);
    glEnd();

    //GARIS  KANAN Belakang
    glBegin(GL_LINES);
    glColor3f(0.0f,0.0f,0.0f);
    glVertex3f(-85.0, -45.0, -90.0);
    glVertex3f(-85.0, 160.0, -90.0);
    glEnd();

    //////////////////////////////////////////////////////////
    //gedung 1 (TENGAH)
    //depan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, -45.0, 90.0);
    glVertex3f(-85.0, 250.0, 90.0);
    glVertex3f(85.0, 250.0, 90.0);
    glVertex3f(85.0, -45.0, 90.0);
    glEnd();

    //belakang
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, -45.0, -90.0);
    glVertex3f(-85.0, 250.0, -90.0);
    glVertex3f(85.0, 250.0, -90.0);
    glVertex3f(85.0, -45.0, -90.0);
    glEnd();

    //kanan
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(85.0, 250.0, 90.0);
    glVertex3f(85.0, -45.0, 90.0);
    glVertex3f(85.0, -45.0, -90.0);
    glVertex3f(85.0, 250.0, -90.0);
    glEnd();

    //kiri
    glBegin(GL_QUADS);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-85.0, 250.0, 90.0);
    glVertex3f(-85.0, -45.0, 90.0);
    glVertex3f(-85.0, -45.0, -90.0);
    glVertex3f(-85.0, 250.0, -90.0);
    glEnd();

    //ATAP GEDUNG
    glBegin(GL_QUADS);
    glColor3f(0.9, 0.9, 0.9);
    glVertex3f(85.0, 250.0, 90.0);
    glVertex3f(85.0, 250.0, -90.0);
    glVertex3f(-85.0, 250.0, -90.0);
    glVertex3f(-85.0, 250.0, 90.0);
    glEnd();
    ////////////////////////////////////////////

	//Atap depan pintu
    glBegin(GL_TRIANGLES);
    glColor3f(0.8f, 0.8f, 0.8f);
    glVertex3f(-30.0, 25.0, 120.0);
    glVertex3f(30.0, 25.0, 120.0);
    glVertex3f(0.0, 65.0, 115.0);
    glEnd();
	//Kanan
    glBegin(GL_POLYGON);
    glColor3f(0.8f, 0.8f, 0.8f);
    glVertex3f(0, 65.0, 115.0);
	glVertex3f(0, 65.0, 46.0);
	glVertex3f(36, 25.0, 95.0);
	glVertex3f(30, 25.0, 120.0);
	glEnd();
	//Kiri
    glBegin(GL_POLYGON);
    glColor3f(0.8f, 0.8f, 0.8f);
    glVertex3f(0, 65.0, 115.0);
	glVertex3f(0, 65.0, 46.0);
	glVertex3f(-36, 25.0, 95.0);
	glVertex3f(-30, 25.0, 120.0);
	glEnd();
	//Bawah
    glBegin(GL_QUADS);
    glColor3f(0.8f, 0.8f, 0.8f);
    glVertex3f(-30.0, 25.0, 90.0);
    glVertex3f(30.0, 25.0, 90.0);
    glVertex3f(30.0, 25.0, 120.0);
    glVertex3f(-30.0, 25.0, 120.0);
    glEnd();

	//Lantai
    glBegin(GL_QUADS);
    glColor3f(1.0,1.0,1.0);
    glVertex3f(-30.0, -40.0, 90.0);
    glVertex3f(30.0, -40.0, 90.0);
    glVertex3f(30.0, -40.0, 120.0);
    glVertex3f(-30.0, -40.0, 120.0);
    glEnd();
	//Lantai Kanan
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(30.0, -45.0, 120.0);
    glVertex3f(30.0, -40.0, 120.0);
    glVertex3f(30.0, -40.0, 90.0);
    glVertex3f(30.0, -45.0, 90.0);
    glEnd();
	//Lantai Kiri
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(-30.0, -45.0, 120.0);
    glVertex3f(-30.0, -40.0, 120.0);
    glVertex3f(-30.0, -40.0, 90.0);
    glVertex3f(-30.0, -45.0, 90.0);
    glEnd();
	//Lantai Depan
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(-30.0, -40.0, 120.0);
    glVertex3f(-30.0, -45.0, 120.0);
    glVertex3f(30.0, -45.0, 120.0);
    glVertex3f(30.0, -40.0, 120.0);
    glEnd();

	//Tangga Lantai
    glBegin(GL_QUADS);
    glColor3f(1.0,1.0,1.0);
    glVertex3f(-30.0, -42.0, 120.0);
    glVertex3f(30.0, -42.0, 120.0);
    glVertex3f(30.0, -42.0, 122.0);
    glVertex3f(-30.0, -42.0, 122.0);
    glEnd();
	//Tangga Kanan
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(30.0, -45.0, 122.0);
    glVertex3f(30.0, -42.0, 122.0);
    glVertex3f(30.0, -42.0, 120.0);
    glVertex3f(30.0, -45.0, 120.0);
    glEnd();
	//Lantai Kiri
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(-30.0, -45.0, 122.0);
    glVertex3f(-30.0, -42.0, 122.0);
    glVertex3f(-30.0, -42.0, 120.0);
    glVertex3f(-30.0, -45.0, 120.0);
    glEnd();
	//Lantai Depan
    glBegin(GL_QUADS);
    glColor3f(1.0f,1.0f,0.5f);
    glVertex3f(-30.0, -42.0, 122.0);
    glVertex3f(-30.0, -45.0, 122.0);
    glVertex3f(30.0, -45.0, 122.0);
    glVertex3f(30.0, -42.0, 122.0);
    glEnd();

//////////////////////////////////////
	//Pintu
	glBegin(GL_POLYGON);
	glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-10.0, -40.0, 90.1);
    glVertex3f(-10.0, 10.0, 90.1);
    glVertex3f(10.0, 10.0, 90.1);
    glVertex3f(10.0, -40.0, 90.1);
    glEnd();

    //Pintu Belakang
	glBegin(GL_POLYGON);
	glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-10.0, -45.0, -90.1);
    glVertex3f(-10.0, 0.0, -90.1);
    glVertex3f(10.0, 0.0, -90.1);
    glVertex3f(10.0, -45.0, -90.1);
    glEnd();
/////////////////////////////////////////////////

    //SAMPING PINTU DEPAN
	//Kaca Jendela Kiri
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(-20.0, -33.0, 90.2);
    glVertex3f(-20.0, 10.0, 90.2);
    glVertex3f(-14.0, 10.0, 90.2);
    glVertex3f(-14.0, -33.0, 90.2);
    glEnd();

	//Kaca Jendela Kanan
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(20.0, -33.0, 90.2);
    glVertex3f(20.0, 10.0, 90.2);
    glVertex3f(14.0, 10.0, 90.2);
    glVertex3f(14.0, -33.0, 90.2);
    glEnd();

    //KACA BESAR
    //Kaca Besar Kiri 1
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(-48.75, -25.0, 90.2);
    glVertex3f(-48.75, 5.0, 90.2);
    glVertex3f(-38.75, 5.0, 90.2);
    glVertex3f(-38.75, -25.0, 90.2);
    glEnd();
	//Kaca Jendela Besar Kiri 2
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(-62.5, -25.0, 90.2);
    glVertex3f(-62.5, 5.0, 90.2);
    glVertex3f(-52.5, 5.0, 90.2);
    glVertex3f(-52.5, -25.0, 90.2);
    glEnd();
	//Kaca Jendela Besar Kiri 3
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(-76.25, -25.0, 90.2);
    glVertex3f(-76.25, 5.0, 90.2);
    glVertex3f(-66.25, 5.0, 90.2);
    glVertex3f(-66.25, -25.0, 90.2);
    glEnd();


	//Kaca Jendela Besar Kanan 1
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(48.75, -25.0, 90.2);
    glVertex3f(48.75, 5.0, 90.2);
    glVertex3f(38.75, 5.0, 90.2);
    glVertex3f(38.75, -25.0, 90.2);
    glEnd();
	//Kaca Jendela Besar Kanan 2
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(62.5, -25.0, 90.2);
    glVertex3f(62.5, 5.0, 90.2);
    glVertex3f(52.5, 5.0, 90.2);
    glVertex3f(52.5, -25.0, 90.2);
    glEnd();
	//Kaca Jendela Besar Kanan 3
	glBegin(GL_POLYGON);
	glColor3f(0.0f, 0.0f, 0.0f);
    glVertex3f(76.25, -25.0, 90.2);
    glVertex3f(76.25, 5.0, 90.2);
    glVertex3f(66.25, 5.0, 90.2);
    glVertex3f(66.25, -25.0, 90.2);
    glEnd();

//////////////////////////////////////////////
    //DEPANN
	//BATAS JENDELA 1
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 95.0, 90.1);
    glVertex3f(-83.0, 68.0, 90.1);
    glVertex3f(83.0, 68.0, 90.1);
    glVertex3f(83.0, 95.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 95.0, 90.1);
    glVertex3f(85.0, 68.0, 90.1);
    glVertex3f(180.0, 68.0, 90.1);
    glVertex3f(180.0, 95.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 95.0, 90.1);
    glVertex3f(-85.0, 68.0, 90.1);
    glVertex3f(-180.0, 68.0, 90.1);
    glVertex3f(-180.0, 95.0, 90.1);
    glEnd();
        //BELAKANG
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 95.0, -90.1);
    glVertex3f(-83.0, 68.0, -90.1);
    glVertex3f(83.0, 68.0, -90.1);
    glVertex3f(83.0, 95.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 95.0, -90.1);
    glVertex3f(85.0, 68.0, -90.1);
    glVertex3f(180.0, 68.0, -90.1);
    glVertex3f(180.0, 95.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 95.0, -90.1);
    glVertex3f(-85.0, 68.0, -90.1);
    glVertex3f(-180.0, 68.0, -90.1);
    glVertex3f(-180.0, 95.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(181.0, 95.0, 90.1);
    glVertex3f(181.0, 68.0, 90.1);
    glVertex3f(181.0, 68.0, -90.1);
    glVertex3f(181.0, 95.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-181.0, 95.0, 90.1);
    glVertex3f(-181.0, 68.0, 90.1);
    glVertex3f(-181.0, 68.0, -90.1);
    glVertex3f(-181.0, 95.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 1
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 95.0, 90.1);
    glVertex3f(-83.0, 105.0, 90.1);
    glVertex3f(83.0, 105.0, 90.1);
    glVertex3f(83.0, 95.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 95.0, 90.1);
    glVertex3f(85.0, 105.0, 90.1);
    glVertex3f(180.0, 105.0, 90.1);
    glVertex3f(180.0, 95.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 95.0, 90.1);
    glVertex3f(-85.0, 105.0, 90.1);
    glVertex3f(-180.0, 105.0, 90.1);
    glVertex3f(-180.0, 95.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 95.0, -90.1);
    glVertex3f(-83.0, 105.0, -90.1);
    glVertex3f(83.0, 105.0, -90.1);
    glVertex3f(83.0, 95.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 95.0, -90.1);
    glVertex3f(85.0, 105.0, -90.1);
    glVertex3f(180.0, 105.0, -90.1);
    glVertex3f(180.0, 95.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 95.0, -90.1);
    glVertex3f(-85.0, 105.0, -90.1);
    glVertex3f(-180.0, 105.0, -90.1);
    glVertex3f(-180.0, 95.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(181.0, 95.0, 90.1);
    glVertex3f(181.0, 105.0, 90.1);
    glVertex3f(181.0, 105.0, -90.1);
    glVertex3f(181.0, 95.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-181.0, 95.0, 90.1);
    glVertex3f(-181.0, 105.0, 90.1);
    glVertex3f(-181.0, 105.0, -90.1);
    glVertex3f(-181.0, 95.0, -90.1);
    glEnd();

    //BATAS JENDELA 2
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 135.0, 90.1);
    glVertex3f(-83.0, 105.0, 90.1);
    glVertex3f(83.0, 105.0, 90.1);
    glVertex3f(83.0, 135.0, 90.1);
    glEnd();
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 135.0, 90.1);
    glVertex3f(85.0, 105.0, 90.1);
    glVertex3f(180.0, 105.0, 90.1);
    glVertex3f(180.0, 135.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 135.0, 90.1);
    glVertex3f(-85.0, 105.0, 90.1);
    glVertex3f(-180.0, 105.0, 90.1);
    glVertex3f(-180.0, 135.0, 90.1);
    glEnd();
        //BELAKANG
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 135.0, -90.1);
    glVertex3f(-83.0, 105.0, -90.1);
    glVertex3f(83.0, 105.0, -90.1);
    glVertex3f(83.0, 135.0, -90.1);
    glEnd();
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 135.0, -90.1);
    glVertex3f(85.0, 105.0, -90.1);
    glVertex3f(180.0, 105.0, -90.1);
    glVertex3f(180.0, 135.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 135.0, -90.1);
    glVertex3f(-85.0, 105.0, -90.1);
    glVertex3f(-180.0, 105.0, -90.1);
    glVertex3f(-180.0, 135.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(181.0, 135.0, 90.1);
    glVertex3f(181.0, 105.0, 90.1);
    glVertex3f(181.0, 105.0, -90.1);
    glVertex3f(181.0, 135.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-181.0, 135.0, 90.1);
    glVertex3f(-181.0, 105.0, 90.1);
    glVertex3f(-181.0, 105.0, -90.1);
    glVertex3f(-181.0, 135.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 2
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 135.0, 90.1);
    glVertex3f(-83.0, 145.0, 90.1);
    glVertex3f(83.0, 145.0, 90.1);
    glVertex3f(83.0, 135.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 135.0, 90.1);
    glVertex3f(-85.0, 145.0, 90.1);
    glVertex3f(-180.0, 145.0, 90.1);
    glVertex3f(-180.0, 135.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 135.0, 90.1);
    glVertex3f(85.0, 145.0, 90.1);
    glVertex3f(180.0, 145.0, 90.1);
    glVertex3f(180.0, 135.0, 90.1);
    glEnd();
        //BELAKANG
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 135.0, -90.1);
    glVertex3f(-83.0, 145.0, -90.1);
    glVertex3f(83.0, 145.0, -90.1);
    glVertex3f(83.0, 135.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 135.0, -90.1);
    glVertex3f(-85.0, 145.0, -90.1);
    glVertex3f(-180.0, 145.0, -90.1);
    glVertex3f(-180.0, 135.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 135.0, -90.1);
    glVertex3f(85.0, 145.0, -90.1);
    glVertex3f(180.0, 145.0, -90.1);
    glVertex3f(180.0, 135.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(181.0, 135.0, 90.1);
    glVertex3f(181.0, 145.0, 90.1);
    glVertex3f(181.0, 145.0, -90.1);
    glVertex3f(181.0, 135.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-181.0, 135.0, 90.1);
    glVertex3f(-181.0, 145.0, 90.1);
    glVertex3f(-181.0, 145.0, -90.1);
    glVertex3f(-181.0, 135.0, -90.1);
    glEnd();

    //BATAS JENDELA 3
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 145.0, 90.1);
    glVertex3f(-83.0, 175.0, 90.1);
    glVertex3f(83.0, 175.0, 90.1);
    glVertex3f(83.0, 145.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 145.0, -90.1);
    glVertex3f(-83.0, 175.0, -90.1);
    glVertex3f(83.0, 175.0, -90.1);
    glVertex3f(83.0, 145.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 3
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 175.0, 90.1);
    glVertex3f(-83.0, 185.0, 90.1);
    glVertex3f(83.0, 185.0, 90.1);
    glVertex3f(83.0, 175.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 175.0, -90.1);
    glVertex3f(-83.0, 185.0, -90.1);
    glVertex3f(83.0, 185.0, -90.1);
    glVertex3f(83.0, 175.0, -90.1);
    glEnd();
    //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(86.0, 175.0, 90.1);
    glVertex3f(86.0, 185.0, 90.1);
    glVertex3f(86.0, 185.0, -90.1);
    glVertex3f(86.0, 175.0, -90.1);
    glEnd();
    //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-86.0, 175.0, 90.1);
    glVertex3f(-86.0, 185.0, 90.1);
    glVertex3f(-86.0, 185.0, -90.1);
    glVertex3f(-86.0, 175.0, -90.1);
    glEnd();

    //BATAS JENDELA 4
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 185.0, 90.1);
    glVertex3f(-83.0, 215.0, 90.1);
    glVertex3f(83.0, 215.0, 90.1);
    glVertex3f(83.0, 185.0, 90.1);
    glEnd();
        //BELAKANG
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-83.0, 185.0, -90.1);
    glVertex3f(-83.0, 215.0, -90.1);
    glVertex3f(83.0, 215.0, -90.1);
    glVertex3f(83.0, 185.0, -90.1);
    glEnd();
        //KANAN
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(86.0, 185.0, 90.1);
    glVertex3f(86.0, 215.0, 90.1);
    glVertex3f(86.0, 215.0, -90.1);
    glVertex3f(86.0, 185.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-86.0, 185.0, 90.1);
    glVertex3f(-86.0, 215.0, 90.1);
    glVertex3f(-86.0, 215.0, -90.1);
    glVertex3f(-86.0, 185.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 4
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 215.0, 90.1);
    glVertex3f(-83.0, 225.0, 90.1);
    glVertex3f(83.0, 225.0, 90.1);
    glVertex3f(83.0, 215.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-83.0, 215.0, -90.1);
    glVertex3f(-83.0, 225.0, -90.1);
    glVertex3f(83.0, 225.0, -90.1);
    glVertex3f(83.0, 215.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(86.0, 215.0, 90.1);
    glVertex3f(86.0, 225.0, 90.1);
    glVertex3f(86.0, 225.0, -90.1);
    glVertex3f(86.0, 215.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-86.0, 215.0, 90.1);
    glVertex3f(-86.0, 225.0, 90.1);
    glVertex3f(-86.0, 225.0, -90.1);
    glVertex3f(-86.0, 215.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 5
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 68.0, 90.1);
    glVertex3f(-85.0, 55.0, 90.1);
    glVertex3f(-180.0, 55.0, 90.1);
    glVertex3f(-180.0, 68.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 68.0, -90.1);
    glVertex3f(-85.0, 55.0, -90.1);
    glVertex3f(-180.0, 55.0, -90.1);
    glVertex3f(-180.0, 68.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-181.0, 68.0, 90.1);
    glVertex3f(-181.0, 55.0, 90.1);
    glVertex3f(-181.0, 55.0, -90.1);
    glVertex3f(-181.0, 68.0, -90.1);
    glEnd();

    //BATAS JENDELA 5
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 55.0, 90.1);
    glVertex3f(-85.0, 25.0, 90.1);
    glVertex3f(-180.0, 25.0, 90.1);
    glVertex3f(-180.0, 55.0, 90.1);
    glEnd();
        //BE3A2ANG
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 55.0, -90.1);
    glVertex3f(-85.0, 25.0, -90.1);
    glVertex3f(-180.0, 25.0, -90.1);
    glVertex3f(-180.0, 55.0, -90.1);
    glEnd();
        //KIRI
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-181.0, 55.0, 90.1);
    glVertex3f(-181.0, 25.0, 90.1);
    glVertex3f(-181.0, 25.0, -90.1);
    glVertex3f(-181.0, 55.0, -90.1);
    glEnd();

    //TEMBOK PEMBATAS 6
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 68.0, 90.1);
    glVertex3f(85.0, 55.0, 90.1);
    glVertex3f(180.0, 55.0, 90.1);
    glVertex3f(180.0, 68.0, 90.1);
    glEnd();
        //BELAKANG
       glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 68.0, -90.1);
    glVertex3f(85.0, 55.0, -90.1);
    glVertex3f(180.0, 55.0, -90.1);
    glVertex3f(180.0, 68.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(181.0, 68.0, 90.1);
    glVertex3f(181.0, 55.0, 90.1);
    glVertex3f(181.0, 55.0, -90.1);
    glVertex3f(181.0, 68.0, -90.1);
    glEnd();


    //TEMBOK PEMBATAS 7
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 24.0, 90.1);
    glVertex3f(85.0, 11.0, 90.1);
    glVertex3f(180.0, 11.0, 90.1);
    glVertex3f(180.0, 24.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 24.0, 90.1);
    glVertex3f(-85.0, 11.0, 90.1);
    glVertex3f(-180.0, 11.0, 90.1);
    glVertex3f(-180.0, 24.0, 90.1);
    glEnd();
    //BELAKANG
       glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, 24.0, -90.1);
    glVertex3f(85.0, 11.0, -90.1);
    glVertex3f(180.0, 11.0, -90.1);
    glVertex3f(180.0, 24.0, -90.1);
    glEnd();
           glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, 24.0, -90.1);
    glVertex3f(-85.0, 11.0, -90.1);
    glVertex3f(-180.0, 11.0, -90.1);
    glVertex3f(-180.0, 24.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(181.0, 24.0, 90.1);
    glVertex3f(181.0, 11.0, 90.1);
    glVertex3f(181.0, 11.0, -90.1);
    glVertex3f(181.0, 24.0, -90.1);
    glEnd();
        //KIRI
            glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-181.0, 24.0, 90.1);
    glVertex3f(-181.0, 11.0, 90.1);
    glVertex3f(-181.0, 11.0, -90.1);
    glVertex3f(-181.0, 24.0, -90.1);
    glEnd();


    //TEMBOK PEMBATAS 8
    glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, -20.0, 90.1);
    glVertex3f(85.0, -33.0, 90.1);
    glVertex3f(180.0, -33.0, 90.1);
    glVertex3f(180.0, -20.0, 90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, -20.0, 90.1);
    glVertex3f(-85.0, -33.0, 90.1);
    glVertex3f(-180.0, -33.0, 90.1);
    glVertex3f(-180.0, -20.0, 90.1);
    glEnd();
    //BELAKANG
       glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(85.0, -33.0, -90.1);
    glVertex3f(85.0, -20.0, -90.1);
    glVertex3f(180.0, -20.0, -90.1);
    glVertex3f(180.0, -33.0, -90.1);
    glEnd();
           glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-85.0, -33.0, -90.1);
    glVertex3f(-85.0, -20.0, -90.1);
    glVertex3f(-180.0, -20.0, -90.1);
    glVertex3f(-180.0, -33.0, -90.1);
    glEnd();
        //KANAN
        glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(181.0, -33.0, 90.1);
    glVertex3f(181.0, -20.0, 90.1);
    glVertex3f(181.0, -20.0, -90.1);
    glVertex3f(181.0, -33.0, -90.1);
    glEnd();
        //KIRI
            glBegin(GL_POLYGON);
	glColor3f(0.9f, 0.9f, 0.9f);
    glVertex3f(-181.0, -33.0, 90.1);
    glVertex3f(-181.0, -20.0, 90.1);
    glVertex3f(-181.0, -20.0, -90.1);
    glVertex3f(-181.0, -33.0, -90.1);
    glEnd();


    //BATAS JENDELA 6
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 55.0, 90.1);
    glVertex3f(85.0, 25.0, 90.1);
    glVertex3f(180.0, 25.0, 90.1);
    glVertex3f(180.0, 55.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_QUADS);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 55.0, -90.1);
    glVertex3f(85.0, 25.0, -90.1);
    glVertex3f(180.0, 25.0, -90.1);
    glVertex3f(180.0, 55.0, -90.1);
    glEnd();
        //Kanan
    glBegin(GL_QUADS);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(181.0, 55.0, 90.1);
    glVertex3f(181.0, 20.0, 90.1);
    glVertex3f(181.0, 20.0, -90.1);
    glVertex3f(181.0, 55.0, -90.1);
    glEnd();

     //BATAS JENDELA 7
	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 10.0, 90.1);
    glVertex3f(85.0, -20.0, 90.1);
    glVertex3f(180.0, -20.0, 90.1);
    glVertex3f(180.0, 10.0, 90.1);
    glEnd();
    	glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 10.0, 90.1);
    glVertex3f(-85.0, -20.0, 90.1);
    glVertex3f(-180.0, -20.0, 90.1);
    glVertex3f(-180.0, 10.0, 90.1);
    glEnd();
        //BELAKANG
        glBegin(GL_QUADS);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(85.0, 10.0, -90.1);
    glVertex3f(85.0, -20.0, -90.1);
    glVertex3f(180.0, -20.0, -90.1);
    glVertex3f(180.0, 10.0, -90.1);
    glEnd();
        glBegin(GL_POLYGON);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-85.0, 10.0, -90.1);
    glVertex3f(-85.0, -20.0, -90.1);
    glVertex3f(-180.0, -20.0, -90.1);
    glVertex3f(-180.0, 10.0, -90.1);
    glEnd();
        //Kanan
    glBegin(GL_QUADS);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(181.0, 10.0, 90.1);
    glVertex3f(181.0, -20.0, 90.1);
    glVertex3f(181.0, -20.0, -90.1);
    glVertex3f(181.0, 10.0, -90.1);
    glEnd();
        //KIRI
        glBegin(GL_QUADS);
	glColor3f(0.8,0.6,0.3);
    glVertex3f(-181.0, 10.0, 90.1);
    glVertex3f(-181.0, -20.0, 90.1);
    glVertex3f(-181.0, -20.0, -90.1);
    glVertex3f(-181.0, 10.0, -90.1);
    glEnd();

//////////////////////////////////////
    //TIANG
	//Tiang Kanan
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(28.0, -40.0, 119.0);
    glVertex3f(28.0, 25.0, 119.0);
    glVertex3f(28.0, 25.0, 116.0);
    glVertex3f(28.0, -40.0, 116.0);
    glEnd();
	//Tiang Kiri
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(22.0, -40.0, 119.0);
    glVertex3f(22.0, 25.0, 119.0);
    glVertex3f(22.0, 25.0, 116.0);
    glVertex3f(22.0, -40.0, 116.0);
    glEnd();
	//Tiang Depan
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(22.0, -40.0, 119.0);
    glVertex3f(22.0, 25.0, 119.0);
    glVertex3f(28.0, 25.0, 119.0);
    glVertex3f(28.0, -40.0, 119.0);
    glEnd();
	//Tiang Belakang
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(22.0, -40.0, 116.0);
    glVertex3f(22.0, 25.0, 116.0);
    glVertex3f(28.0, 25.0, 116.0);
    glVertex3f(28.0, -40.0, 116.0);
    glEnd();

	//Tiang Kanan
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-28.0, -40.0, 119.0);
    glVertex3f(-28.0, 25.0, 119.0);
    glVertex3f(-28.0, 25.0, 116.0);
    glVertex3f(-28.0, -40.0, 116.0);
    glEnd();
	//Tiang Kiri
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-22.0, -40.0, 119.0);
    glVertex3f(-22.0, 25.0, 119.0);
    glVertex3f(-22.0, 25.0, 116.0);
    glVertex3f(-22.0, -40.0, 116.0);
    glEnd();
	//Tiang Depan
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-22.0, -40.0, 119.0);
    glVertex3f(-22.0, 25.0, 119.0);
    glVertex3f(-28.0, 25.0, 119.0);
    glVertex3f(-28.0, -40.0, 119.0);
    glEnd();
	//Tiang Belakang
    glBegin(GL_QUADS);
    glColor3f(1.0f, 0.5f, 0.0f);
    glVertex3f(-22.0, -40.0, 116.0);
    glVertex3f(-22.0, 25.0, 116.0);
    glVertex3f(-28.0, 25.0, 116.0);
    glVertex3f(-28.0, -40.0, 116.0);
    glEnd();

    //////////////////////////////////////////
	//JALAN 1
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,1.0f);
    glVertex3f(30.0, -44.0, 125.0);
    glVertex3f(-30.0, -44.0, 125.0);
    glVertex3f(-30.0, -44.0, 350.0);
    glVertex3f(30.0, -44.0, 350.0);
    glEnd();
        //JALAN KANAN 1
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,1.0f);
    glVertex3f(220.0, -44.0, 135.0);
    glVertex3f(30.0, -44.0, 135.0);
    glVertex3f(30.0, -44.0, 150.0);
    glVertex3f(220.0, -44.0, 150.0);
    glEnd();
        //JALAN KANAN 2
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,1.0f);
    glVertex3f(220.0, -44.0, 150.0);
    glVertex3f(190.0, -44.0, 150.0);
    glVertex3f(190.0, -44.0, 190.0);
    glVertex3f(220.0, -44.0, 190.0);
    glEnd();
        //JALAN KIRI 1
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,1.0f);
    glVertex3f(-220.0, -44.0, 135.0);
    glVertex3f(30.0, -44.0, 135.0);
    glVertex3f(30.0, -44.0, 150.0);
    glVertex3f(-220.0, -44.0, 150.0);
    glEnd();
        //JALAN KIRI 2
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,1.0f);
    glVertex3f(-220.0, -44.0, 150.0);
    glVertex3f(-190.0, -44.0, 150.0);
    glVertex3f(-190.0, -44.0, 190.0);
    glVertex3f(-220.0, -44.0, 190.0);
    glEnd();


	//RUMPUT
    glBegin(GL_QUADS);
    glColor3f(0.0f, 0.8f, 0.0f);
    glVertex3f(-600.0, -45.0, -600.0);
    glVertex3f(600.0, -45.0, -600.0);
    glVertex3f(600.0, -45.0, 600.0);
    glVertex3f(-600.0, -45.0, 600.0);
    glEnd();

    	//Lantai Gedung
    glBegin(GL_QUADS);
    glColor3f(0.0f,0.7f,1.0f);
    glVertex3f(-180.0, -44.0, -90.0);
    glVertex3f(180.0, -44.0, -90.0);
    glVertex3f(180.0, -44.0, 90.0);
    glVertex3f(-180.0, -44.0, 90.0);
    glEnd();

    //KOLAM RENANG
    //ALAS kolam KANAN
    glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,0.4f);
    glVertex3f(70.0, -44.0, 190.0);
    glVertex3f(350.0, -44.0, 190.0);
    glVertex3f(350.0, -44.0, 310.0);
    glVertex3f(70.0, -44.0, 310.0);
    glEnd();
        //ALAS KOLAM KIRI
        glBegin(GL_QUADS);
    glColor3f(0.9f,0.9f,0.4f);
    glVertex3f(-90.0, -44.0, 190.0);
    glVertex3f(-350.0, -44.0, 190.0);
    glVertex3f(-350.0, -44.0, 300.0);
    glVertex3f(-90.0, -44.0, 300.0);
    glEnd();

        //Kiri kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(120.0, -44.0, 230.0);
    glVertex3f(120.0, -35.0, 230.0);
    glVertex3f(120.0, -35.0, 280.0);
    glVertex3f(120.0, -44.0, 280.0);
    glEnd();
        //Kanan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(200.0, -44.0, 230.0);
    glVertex3f(200.0, -35.0, 230.0);
    glVertex3f(200.0, -35.0, 280.0);
    glVertex3f(200.0, -44.0, 280.0);
    glEnd();
        //Depan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(120.0, -44.0, 280.0);
    glVertex3f(120.0, -35.0, 280.0);
    glVertex3f(200.0, -35.0, 280.0);
    glVertex3f(200.0, -44.0, 280.0);
    glEnd();
        //Belakang Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(120.0, -44.0, 230.0);
    glVertex3f(120.0, -35.0, 230.0);
    glVertex3f(200.0, -35.0, 230.0);
    glVertex3f(200.0, -44.0, 230.0);
    glEnd();
    //AIR 1
    glBegin(GL_QUADS);
    glColor3f(0.0f,0.7f,1.0f);
    glVertex3f(121.0, -40.0, 229.0);
    glVertex3f(199.0, -40.0, 229.0);
    glVertex3f(199.0, -40.0, 279.0);
    glVertex3f(121.0, -40.0, 279.0);
    glEnd();

        //AIR 2
        glBegin(GL_QUADS);
    glColor3f(0.0f,0.7f,1.0f);
    glVertex3f(199.0, -40.0, 229.0);
    glVertex3f(249.0, -40.0, 229.0);
    glVertex3f(249.0, -40.0, 279.0);
    glVertex3f(199.0, -40.0, 279.0);
    glEnd();
        //Kanan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(250.0, -44.0, 230.0);
    glVertex3f(250.0, -35.0, 230.0);
    glVertex3f(250.0, -35.0, 280.0);
    glVertex3f(250.0, -44.0, 280.0);
    glEnd();
        //Depan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(200.0, -44.0, 280.0);
    glVertex3f(200.0, -35.0, 280.0);
    glVertex3f(250.0, -35.0, 280.0);
    glVertex3f(250.0, -44.0, 280.0);
    glEnd();
        //Belakang Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(200.0, -44.0, 230.0);
    glVertex3f(200.0, -35.0, 230.0);
    glVertex3f(250.0, -35.0, 230.0);
    glVertex3f(250.0, -44.0, 230.0);
    glEnd();

        //AIR 3
    glBegin(GL_QUADS);
    glColor3f (0.0f,0.7f,1.0f);
    glVertex3f(-171.0, -40.0, 219.0);
    glVertex3f(-270.0, -40.0, 219.0);
    glVertex3f(-270.0, -40.0, 269.0);
    glVertex3f(-171.0, -40.0, 269.0);
    glEnd();
    //Kiri kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(-270.0, -44.0, 220.0);
    glVertex3f(-270.0, -35.0, 220.0);
    glVertex3f(-270.0, -35.0, 270.0);
    glVertex3f(-270.0, -44.0, 270.0);
    glEnd();
        //Kanan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(-171.0, -44.0, 220.0);
    glVertex3f(-171.0, -35.0, 220.0);
    glVertex3f(-171.0, -35.0, 270.0);
    glVertex3f(-171.0, -44.0, 270.0);
    glEnd();
        //Depan Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(-171.0, -44.0, 270.0);
    glVertex3f(-171.0, -35.0, 270.0);
    glVertex3f(-270.0, -35.0, 270.0);
    glVertex3f(-270.0, -44.0, 270.0);
    glEnd();
        //Belakang Kolam
        glBegin(GL_QUADS);
    glColor3f(0.8f,0.8f,1.0f);
    glVertex3f(-171.0, -44.0, 220.0);
    glVertex3f(-171.0, -35.0, 220.0);
    glVertex3f(-270.0, -35.0, 220.0);
    glVertex3f(-270.0, -44.0, 220.0);
    glEnd();

    //TENDA KANAN
    //Depan
    glBegin(GL_TRIANGLES);
    glColor3f(0.5f,1.0f,1.0f);
    glVertex3f(270.0, -20.0, 300.0);
    glVertex3f(320.0, -20.0, 300.0);
    glVertex3f(295.0, 0.0, 300.0);
    glEnd();
    //Belakang
        glBegin(GL_TRIANGLES);
    glColor3f(0.5f,1.0f,1.0f);
    glVertex3f(270.0, -20.0, 290.0);
    glVertex3f(320.0, -20.0, 290.0);
    glVertex3f(295.0, 0.0, 290.0);
    glEnd();
	//Kanan
        glBegin(GL_POLYGON);
    glColor3f(0.6f,0.7f,1.0f);
    glVertex3f(295, 0.0, 290.0);
	glVertex3f(320, -20.0, 290.0);
	glVertex3f(320, -20.0, 300.0);
	glVertex3f(295, 0.0, 300.0);
	glEnd();
	// Kiri
        glBegin(GL_POLYGON);
    glColor3f(0.6f,0.7f,1.0f);
    glVertex3f(295, 0.0, 290.0);
	glVertex3f(270, -20.0, 290.0);
	glVertex3f(270, -20.0, 300.0);
	glVertex3f(295, 0.0, 300.0);
	glEnd();
	//TIANG
	    glBegin(GL_LINES);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(295.0, -1.0 , 295.0);
    glVertex3f(295.0, -44.0 , 295.0);
    glEnd();
        glBegin(GL_LINES);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(295.0, -1.0 , 296.0);
    glVertex3f(295.0, -44.0 , 296.0);
    glEnd();

    //TENDA KIRI
        //DEPAN
    glBegin(GL_TRIANGLES);
    glColor3f(0.5f,1.0f,1.0f);
    glVertex3f(-270.0, -20.0, 250.0);
    glVertex3f(-320.0, -20.0, 250.0);
    glVertex3f(-295.0, 0.0, 250.0);
    glEnd();
    //Belakang
        glBegin(GL_TRIANGLES);
    glColor3f(0.5f,1.0f,1.0f);
    glVertex3f(-270.0, -20.0, 240.0);
    glVertex3f(-320.0, -20.0, 240.0);
    glVertex3f(-295.0, 0.0, 240.0);
    glEnd();
	//Kanan
        glBegin(GL_POLYGON);
    glColor3f(0.6f,0.7f,1.0f);
    glVertex3f(-295, 0.0, 240.0);
	glVertex3f(-320, -20.0, 240.0);
	glVertex3f(-320, -20.0, 250.0);
	glVertex3f(-295, 0.0, 250.0);
	glEnd();
	// Kiri
        glBegin(GL_POLYGON);
    glColor3f(0.6f,0.7f,1.0f);
    glVertex3f(-295, 0.0, 240.0);
	glVertex3f(-270, -20.0, 240.0);
	glVertex3f(-270, -20.0, 250.0);
	glVertex3f(-295, 0.0, 250.0);
	glEnd();
	//TIANG
	    glBegin(GL_LINES);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-295.0, -1.0 , 245.0);
    glVertex3f(-295.0, -44.0 , 245.0);
    glEnd();
        glBegin(GL_LINES);
    glColor3f(0.7f,0.7f,0.7f);
    glVertex3f(-295.0, -1.0 , 245.0);
    glVertex3f(-295.0, -44.0 , 245.0);
    glEnd();

///////////////////////////////////
    //Matahari
        glBegin(GL_LINE_LOOP);
    glColor3f(1.0f, 0.7f, 0.0f);
    ngon(500,400,500,85,1);
    ngon(500,400,500,80,1);
    ngon(500,400,500,75,1);
    ngon(500,400,500,70,1);
    ngon(500,400,500,65,1);
    ngon(500,400,500,60,1);
    ngon(500,400,500,55,1);
    glEnd();
        glBegin(GL_LINE_LOOP);
    glColor3f(1.0f, 0.7f, 0.0f);
    ngon(500,400,500,50,1);
    ngon(500,400,500,45,1);
    ngon(500,400,500,40,1);
    ngon(500,400,500,35,1);
    ngon(500,400,500,30,1);
    ngon(500,400,500,25,1);
    ngon(500,400,500,20,1);
    ngon(500,400,500,15,1);
    ngon(500,400,500,10,1);
    ngon(500,400,500,5,1);
    glEnd();
//////////////////////

    //PERLENGKAPAN
    //lemari
    glPushMatrix();
	glEnable(GL_COLOR_MATERIAL);
	glColor3f(0.5, 0.3, 0);
	glTranslatef(92, -40, -38);
	glScalef(60, 80, 40);
	glutSolidCube(0.1);
	glDisable(GL_COLOR_MATERIAL);
	glPopMatrix();
        glPushMatrix();
	glEnable(GL_COLOR_MATERIAL);
	glColor3f(0.5, 0.3, 0);
	glTranslatef(92, -34, -38);
	glScalef(60, 80,40);
	glutSolidCube(0.1);
	glDisable(GL_COLOR_MATERIAL);
	glPopMatrix();
        glBegin(GL_LINES);
    glColor3f(0.0,0.0,0.0);
    glVertex3f(92,-43,-35);
    glVertex3f(92,-32,-35);
    glEnd();
        glBegin(GL_POINTS);
    glColor3f(0.0,0.0,0.0);
    glVertex3f(90.0,-35.0,-35.0);
    glEnd();
        glBegin(GL_POINTS);
    glColor3f(0.0,0.0,0.0);
    glVertex3f(94.0,-35.0,-35.0);
    glEnd();

    //Kasur, Bantal, dan Selimut
	glPushMatrix();
	glEnable(GL_COLOR_MATERIAL);
	glColor3f(0.294, 0.042, 0.902);
	glTranslatef(95, -42, -8);
	glScalef(200, 50, 240);
	glutSolidCube(0.1);
	glDisable(GL_COLOR_MATERIAL);
	glPopMatrix();

	glPushMatrix();
	glEnable(GL_COLOR_MATERIAL);
	glColor3f(1, 1, 1);
	glTranslatef(95, -41, -16);
	glScalef(50, 45, 29);
	glutSolidCube(0.1);
	glDisable(GL_COLOR_MATERIAL);
	glPopMatrix();

	glPushMatrix();
	glEnable(GL_COLOR_MATERIAL);
	glColor3f(0.976, 0.584, 0.114);
	glTranslatef(95, -41, -6);
	glScalef(200, 45, 140);
	glutSolidCube(0.1);
	glDisable(GL_COLOR_MATERIAL);
	glPopMatrix();

    //kursi
     glBegin(GL_QUADS);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(97,-37.0,55.0);
    glVertex3f(105,-37.0,55.0);
    glVertex3f(105,-37.0,50.0);
    glVertex3f(97,-37.0,50.0);
    glEnd();
        glBegin(GL_QUADS);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(97,-37.0,50.0);
    glVertex3f(105,-37.0,50.0);
    glVertex3f(105,-26.0,49.0);
    glVertex3f(97,-26.0,49.0);
    glEnd();
    //KAKI KURSI
        glBegin(GL_LINES);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(98.0,-37,50.0);
    glVertex3f(98.0,-43,50.0);
    glEnd();
        glBegin(GL_LINES);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(104.0,-37,50.0);
    glVertex3f(104.0,-43,50.0);
    glEnd();
        glBegin(GL_LINES);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(98.0,-37,54.0);
    glVertex3f(98.0,-43,54.0);
    glEnd();
        glBegin(GL_LINES);
    glColor3f(0.545,0.271,0.075);
    glVertex3f(104.0,-37,54.0);
    glVertex3f(104.0,-43,54.0);
    glEnd();

    glPopMatrix();
    glutSwapBuffers();
}

void idle()
{
    if(!mouseDown)
    {
        xrot += 0.3f;
        yrot += 0.4f;
    }
    glutPostRedisplay();
}

void mouseMotion(int x,int y)
{
    if(mouseDown)
    {
        yrot = x - xdiff;
        xrot = y + ydiff;
        glutPostRedisplay();
    }
}

void mouse(int button, int state, int x, int y)
{
    if(button == GLUT_LEFT_BUTTON && state == GLUT_DOWN)
    {
        mouseDown = true;
        xdiff = x - yrot;
        ydiff = -y + xrot;
    }
    else
        mouseDown = false;
}


void keyboard(unsigned char key, int x, int y){

    //Untuk zoom in
    if (key=='q')d +=10;
    else if(key=='Q')d +=10;
    //Untuk zoom out
    if (key=='e')d +=-10;
    else if(key=='E')d +=-10;

    switch (key)
    {
    case '1': //fungsi keyboard untuk melihat interior
        if (is_depth)
        {
            is_depth = 0;
            glDisable(GL_DEPTH_TEST);
        }
        else{
        is_depth = 1;
        glEnable(GL_DEPTH_TEST);
        }

    // ATAS - BAWAH
    case 'w':
    case 'W':
		angleY += -5.0;
		break;
	case 's':
	case 'S':
        angleY += 5.0;
		break;

    // KANAN - KIRI
    case 'd':
    case 'D':
		angleX += -5.0;
		break;
	case 'a':
    case 'A':
		angleX += 5.0;
		break;

}
tampil();
}

void ukuran(int lebar, int tinggi)
{
	    if (tinggi == 0) tinggi = 1;

    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluPerspective(110.0, lebar / tinggi, 5.0, 1000.0);
    glTranslatef(0.0, -200.0, -600.0);
    glMatrixMode(GL_MODELVIEW);
}