# Book PPL API



## Request
	<?xml version="1.0"?>
	<library>
		<book uuid="bk101">
			<desc><![CDATA[Gambardella, Matthew]]></author>
			<title><![CDATA[XML Developer's Guide]]></title>
			<genre><![CDATA[Computer]]></genre>
			<publish_date>2000-10-01</publish_date>
			<description><![CDATA[An in-depth look at creating applications with XML.]]></description>
		</book>
		<book uuid="bk102">
			<author><![CDATA[Ralls, Kim]]></author>
			<title><![CDATA[Midnight Rain]]></title>
			<genre><![CDATA[Fantasy]]></genre>
			<publish_date>2000-12-16</publish_date>
			<description><![CDATA[A former architect battles corporate zombies, an evil sorceress, and her own childhood to become queen of the world.]]></description>
		</book>
		<book uuid="bk103">
			<author><![CDATA[Corets, Eva]]></author>
			<title><![CDATA[Maeve Ascendant]]></title>
         <genre><![CDATA[Fantasy]]></genre>
         <publish_date>2000-11-17</publish_date>
         <description><![CDATA[After the collapse of a nanotechnology society in England, the young survivors lay the foundation for a new society.]]></description>
      </book>
      <book uuid="bk104">
         <author><![CDATA[Corets, Eva]]></author>
         <title><![CDATA[Oberon's Legacy]]></title>
         <genre><![CDATA[Fantasy]]></genre>
         <publish_date>2001-03-10</publish_date>
         <description><![CDATA[In post-apocalypse England, the mysterious agent known only as Oberon helps to create a new life for the inhabitants of London. Sequel to Maeve Ascendant.]]></description>
      </book>
      <book uuid="bk105">
         <author><![CDATA[Corets, Eva]]></author>
         <title><![CDATA[The Sundered Grail]]></title>
         <genre><![CDATA[Fantasy]]></genre>
         <publish_date>2001-09-10</publish_date>
         <description><![CDATA[The two daughters of Maeve, half-sisters, battle one another for control of England. Sequel to Oberon's Legacy.]]></description>
      </book>
	</library>
* *uuid가 전송할 컨텐츠의 key*
* *description 내에 소설 문장을 넣어 전송*
* *json 형태로도 전송 가능*

## Response
	<?xml version="1.0"?>
	<library>
	   <book uuid="bk101">
	      <keyword>
	      	<location>2</location>
	      	<category>action</category>
	      	<word>look</word>
	      </keyword>
	      <keyword>
	      	<location>5</location>
	      	<category>object</category>
	      	<word>applications</word>
	      </keyword>
	   </book>
	   <book uuid="bk102">
	      <keyword>
	      	<location>1</location>
	      	<category>job</category>
	      	<word>former</word>
	      </keyword>
	      <keyword>
	      	<location>8</location>
	      	<category>job</category>
	      	<word>applications</word>
	      </keyword>
	      <keyword>
	      	<location>18</location>
	      	<category>location</category>
	      	<word>world</word>
	      </keyword>
	   </book>
	   <book uuid="bk103">
	      <keyword>
	      	<location>1</location>
	      	<category>status</category>
	      	<word>collapse</word>
	      </keyword>
	      <keyword>
	      	<location>8</location>
	      	<category>technology</category>
	      	<word>nanotechnology</word>
	      </keyword>
	   </book>
	   <book uuid="bk104">
	      <keyword>
	      	<location>2</location>
	      	<category>location</category>
	      	<word>England</word>
	      </keyword>
	      <keyword>
	      	<location>20</location>
	      	<category>location</category>
	      	<word>London</word>
	      </keyword>
	   </book>
	   <book uuid="bk105">
	      <keyword>
	      	<location>6</location>
	      	<category>relation</category>
	      	<word>battle</word>
	      </keyword>
	   </book>
	</library>
* *Async로 처리*
* *요청받았던 uuid별로 결과값을 전송*
* *location은 전체컨텐츠에서 공백문자로 분리된 위치 값*
* *json 형태로도 전송 가능*