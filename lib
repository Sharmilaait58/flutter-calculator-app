import 'package:flutter/material.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatefulWidget {
  const MainApp({super.key});

  @override
  State<MainApp> createState() => _MainAppState();
}

class _MainAppState extends State<MainApp> {
  double size = 0;
  String inputvalue = "";
  String calculatorvalue = "";
  String operator = "";
  double calc = 0;
  double input = 0;

  @override
  Widget build(BuildContext context) {
    size = MediaQuery.of(context).size.width / 5.5; // ONLY CHANGE HERE
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        backgroundColor: Colors.black,
        body: Column(
          mainAxisAlignment: MainAxisAlignment.end,
          children: [
            Container(
              alignment: Alignment.bottomRight,
              padding: EdgeInsets.all(20),
              child: Text(
                inputvalue.isEmpty ? "0" : inputvalue,
                style: TextStyle(color: Colors.white, fontSize: 100),
              ),
            ),
            Column(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    calcButton("C", Colors.grey),
                    calcButton("/", Colors.orange),
                    calcButton("*", Colors.orange),
                    calcButton("-", Colors.orange),
                  ],
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    calcButton("7", Colors.white),
                    calcButton("8", Colors.white),
                    calcButton("9", Colors.white),
                    calcButton("+", Colors.orange),
                  ],
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    calcButton("4", Colors.white),
                    calcButton("5", Colors.white),
                    calcButton("6", Colors.white),
                    calcButton("=", Colors.orange),
                  ],
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    calcButton("1", Colors.white),
                    calcButton("2", Colors.white),
                    calcButton("3", Colors.white),
                    calcButton("0", Colors.white),
                  ],
                ),
              ],
            ),
            SizedBox(height: 20),
          ],
        ),
      ),
    );
  }

  Widget calcButton(String text, Color bgcolor) {
    return GestureDetector(
      onTap: () {
        setState(() {
          if (text == "C") {
            inputvalue = "";
            calculatorvalue = "";
            operator = "";
            calc = 0;
            input = 0;
          } 
          else if (text == "+" || text == "-" || text == "*" || text == "/") {
            if (inputvalue != "") {
              calc = double.parse(inputvalue);
              operator = text;
              inputvalue = "";
            }
          } 
          else if (text == "=") {
            if (inputvalue != "" && operator != "") {
              input = double.parse(inputvalue);
              double result = 0;
              if (operator == "+") {
                result = calc + input;
              } else if (operator == "-") {
                result = calc - input;
              } else if (operator == "*") {
                result = calc * input;
              } else if (operator == "/") {
                result = calc / input;
              }
              inputvalue = result.toString();
            }
          } 
          else {
            inputvalue = inputvalue + text;
          }
        });
      },
      child: Container(
        decoration: BoxDecoration(
          color: bgcolor,
          borderRadius: BorderRadius.circular(100),
        ),
        margin: EdgeInsets.all(10),
        height: size,
        width: size,
        alignment: Alignment.center,
        child: Text(
          text,
          style: TextStyle(
            color: bgcolor == Colors.white ? Colors.black : Colors.white, 
            fontSize: 30
          ),
        ),
      ),
    );
  }
}