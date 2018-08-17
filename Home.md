 body
{
margin:0;
padding:0;
}

section{
width:auto;
height:100vh;
overflow:hidden;
}

section img{
width:100%;
}

section:before{
content: ' NEERAJ UPADHYAY';
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
background: #f00;
mix-blend-mode: hue;
animation: animate 20s linear infinite;
}

@keyframes animate
{
0%
{background: #red;
}

10%
{background: #red;
}

20%
{background: #blue;
}

40%
{background: #f0f;
}

60%
{background: #0ff;
}

80%
{background: #0f0;
}

100%
{background: #f00;
}

}

