```CSS
body {
	font-family: 'Inconsolata', monospace;
	background-color: rgb(5%, 45%, 72%);
	color: rgb(4%, 25%, 40%);
}
header {
	text-align: center;
}
#logo {
	width: 50vw;
}
.entete {
	margin: 2% auto;
	padding: 1%;
	width: 72%;
	color: white;
}
h1 {
	font-size: 3vw;
}
article  {
	border-radius: 0.5em;
	background-color: rgb(4%, 25%, 40%);
}
p {
	font-size: 2vw;
}
ul {
	padding: 2% 0;
	margin: 0;
	margin-bottom: 2%;
	width: 50%;

	list-style: none;

	border-radius: 0.5em;
	background-color: white;
}
li {
	margin: 2%;
	width: 10vh;
	height: 10vh;
  	line-height: 10vh;

	font-family: 'Inconsolata', monospace;
	text-align: center;
	font-size: 2vw;
	color: white;
	
	border-radius: 10%;
	background-color: rgb(7%, 50%, 75%);
}


.parent {
	  display: -webkit-box;
	  display: -moz-box;
	  display: -ms-flexbox;
	  display: -moz-flex;
	  display: -webkit-flex;
	  display: flex;
}
.enfant {
	
}
/* flex-direction */
.row {
	-webkit-flex-direction: row; 
  	flex-direction: row;
}
.row-reverse {
	-webkit-flex-direction: row-reverse; 
  	flex-direction: row-reverse;
}
.column {
	-webkit-flex-direction: column; 
	flex-direction: column;
}
.column-reverse {
	-webkit-flex-direction: column-reverse; 
  	flex-direction: column-reverse;
}

/* flex-wrap */
.nowrap {
	-webkit-flex-wrap: nowrap;
  	flex-wrap: nowrap;
}
.wrap {
	-webkit-flex-wrap: wrap;
  	flex-wrap: wrap;
}
.wrap-reverse {
	-webkit-flex-wrap: wrap-reverse;
  	flex-wrap: wrap-reverse;
}

/* flex-flow */
.flex-flow {
	-webkit-flex-flow: wrap row;
  	flex-flow: wrap row;
}

/* justify-content */
#justify-content ul {
	width: 100%;
}
.flex-start {
	justify-content: flex-start;
}
.flex-end {
	justify-content: flex-end;
}
.center {
	justify-content: center;
}
.space-between {
	justify-content: space-between;
}
.space-around {
	justify-content: space-around;
}
.space-evenly {
	justify-content: space-evenly;
}

/* align-items */
#align-items ul {
	width: 100%;
}
#align-items li {
	width: 20%;
	height: 20%;
	font-size: 1em;
	border-radius: 1vw;
}
#align-items .baseline li:first-child, #align-items .baseline li:nth-child(3) {
	height: 30vh;
}
#align-items .baseline li:nth-child(2) {
	height: 20vh;	
}
#align-items .baseline li:last-child {
	height: 40vh;
}
#align-items p {
	display: box;
	background-color: rgb(4%, 25%, 40%); 
}
#align-items .stretch li {
	height: auto;
}
#align-items .flex-start {
	-webkit-align-items: flex-start;
	align-items: flex-start;
}
#align-items .flex-end {
	-webkit-align-items: flex-end; 
  	align-items: flex-end;
}
#align-items .center {
	-webkit-align-items: center; 
  	align-items: center;
}
#align-items .baseline {
	-webkit-align-items: baseline; 
  	align-items: baseline;
}
#align-items .stretch {
	-webkit-align-items: stretch; 
  	align-items: stretch;
}

/* align-content */
#align-content ul {
	-webkit-flex-flow: row wrap;
  	flex-flow: row wrap;
}
#align-content li {
	margin: 0;
	width: 20%;
	height: 20%;
	font-size: 1em;
	border-radius: 1vw;
	-webkit-flex-flow: wrap row;
  	flex-flow: wrap row;
}
#align-content p {
	display: box;
	background-color: rgb(4%, 25%, 40%); 
}
#align-content  .flex-start {
	-webkit-align-content: flex-start;
	align-content: flex-start;
}
#align-content  .flex-end {
	-webkit-align-content: flex-end; 
  	align-content: flex-end;
}
#align-content .center {
	-webkit-align-content: center; 
  	align-content: center;
}
#align-content .space-between {
	-webkit-align-content: space-between; 
  	align-content: space-between;
}
#align-content .space-around {
	-webkit-align-content: space-around; 
  	align-content: space-around;
}
#align-content .stretch {
	-webkit-align-content: space-around; 
  	align-content: space-around;
}
```