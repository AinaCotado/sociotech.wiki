**[codi diagrama de fluxe superpop]**

* * * * var t1, t2, t3, t4; //preguntas
* * * * var b1, b2, b3, b4, b5, b6, b7, b8;
* * * * var r1, r2, r3, r4; //respuestas

* * * * var r1=null
* * * * var r2=null
* * * * var r3=null
* * * * var r4=null

* * * * function setup(){

* * * *   title = createDiv('¿Cómo es tu amiga IDEAL?');
* * * *   title.style('font-size', '16px');
* * * *   title.style('color', '#ff0000');


* * * *   t1 = createDiv('El cuento de hadas de tu compi y tú es de ¡¡aventuras a tope!!');
* * * *   b1 = createButton("no");
* * * * //  b1.position(50, 300);
* * * *   b1.mousePressed(clickFun1n);
* * * *     r1=false;
* * * *   b2 = createButton('si');
* * * * //  b2.position(10, 300);
* * * *   b2.mousePressed(clickFun1y);
* * * *     r1=true;
* * * * }

* * * * function clickFun1n(){
* * * *  
* * * *   t2 = createDiv('Si tu colega tuviera un superpoder sería el de leer tu mente.');
* * * *   b3 = createButton('no');
* * * * //  b3.position(50, 500);
* * * *   b4 = createButton('si');
* * * * //  b4.position(10, 500);
* * * *   b3.mousePressed(clickFun2n);
* * * *     r2 = false
* * * *   b4.mousePressed(clickFun2y);
* * * *     r2 = true
* * * * }

* * * * function clickFun1y(){
* * * *   
* * * *   t3 = createDiv('Cuando te has metido en un gran lío llamas a tu friend para que lo solucione.');
* * * *   b5 = createButton('no');
* * * * //  b5.position(50, 500);
* * * *   b6 = createButton('si');
* * * * //  b6.position(10, 500);
* * * *   b5.mousePressed(clickFun3n);
* * * *     r3 = false
* * * *   b6.mousePressed(clickFun3y);
* * * *     r3 = true
* * * * }

* * * * function clickFun2n(){

* * * *   t4 = createDiv('Con ella te partes de risa, ¡es la mejor contando chistes!');
* * * *   b7 = createButton('no');
* * * * //  b7.position(50, 500);
* * * *   b8 = createButton('si');
* * * * //  b8.position(10, 500);
* * * *   b7.mousePressed(clickFun4n);
* * * *     r4 = false
* * * *   b8.mousePressed(clickFun4y);
* * * *     r4 = true
* * * * }