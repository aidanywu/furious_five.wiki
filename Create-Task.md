
<!DOCTYPE html>
<html lang="en">
<head>
    <title> Calculator </title>
</head>
<style>
    html, body {
        background-color: black;
    }
    table {
            margin: auto;
            background-color: black;
            width: 300px;
            height: 300px;
            text-align: center;
        }

        input {
            outline: 0;
            position: relative;
            left: 5px;
            top: 5px;
            border: 0;
            color: $black;
            background-color: #fff;
            width: 60px;
            height: 50px;
            float: left;
            margin: 5px;
            font-size: 20px;
            margin-bottom: 15px;
        }

        input:hover {
            border: 0 $black;
            color: #495069;
            background-color: #fff;
            border-radius: 4px;
            width: 60px;
            height: 50px;
            float: left;
            margin: 5px;
            font-size: 20px;
            box-shadow: 0 4px #abcecb;
        }

        #display {
            width: 280px;
            max-width: 300px;
            font-size: 26px;
            text-align: right;
            background-color: #859274;
            box-shadow: $black;
        }
        /*operator = addition subraction multiplication division*/
        .operator {
            background-color: #ceead8;
            position: relative;
        }

        .operator:hover {
            background-color: #ceead8;
            box-shadow: 0 4px #b0d2cf;
        }

        #clear {
            float: left;
            position: relative;
            display: block;
            background-color: #d55a60;
        }

        #clear:hover {
            float: left;
            display: block;
            background-color: #c05c65;
            margin-bottom: 15px;
            box-shadow: 0 4px #c05c65;
        }
    </style>
<body>
<form name="calculator">
    <table>
        <tr>
            <td colspan="4">
                <input type="text" name="display" id="display" disabled>

            </td>
        </tr>
        <tr>
            <td><input type="button" name="one" value="1" onclick="calculator.display.value += '1'"></td>
            <td><input type="button" name="two" value="2" onclick="calculator.display.value += '2'"></td>
            <td><input type="button" name="three" value="3" onclick="calculator.display.value += '3'"></td>
            <td><input type="button" class="operator" name="plus" value="+" onclick="calculator.display.value += '+'"></td>
        </tr>
        <tr>
            <td><input type="button" name="four" value="4" onclick="calculator.display.value += '4'"></td>
            <td><input type="button" name="five" value="5" onclick="calculator.display.value += '5'"></td>
            <td><input type="button" name="six" value="6" onclick="calculator.display.value += '6'"></td>
            <td><input type="button" class="operator" name="minus" value="-" onclick="calculator.display.value += '-'"></td>
        </tr>
        <tr>
            <td><input type="button" name="seven" value="7" onclick="calculator.display.value += '7'"></td>
            <td><input type="button" name="eight" value="8" onclick="calculator.display.value += '8'"></td>
            <td><input type="button" name="nine" value="9" onclick="calculator.display.value += '9'"></td>
            <td><input type="button" class="operator" name="times" value="x" onclick="calculator.display.value += '*'"></td>
        </tr>
        <tr>
            <td><input type="button" id="clear" name="clear" value="c" onclick="calculator.display.value = ''"></td>
            <td><input type="button" name="zero" value="0" onclick="calculator.display.value += '0'"></td>
            <td><input type="button" name="doit" value="=" onclick="calculator.display.value = eval(calculator.display.value)"></td>
            <td><input type="button" class="operator" name="div" value="/" onclick="calculator.display.value += '/'"></td>

        </tr>
    </table>
</form>
</body>
</html>
<!-- tutorial credit: https://codeburst.io/making-a-calculator-with-basic-html-css-and-javascript-part-1-1e4288f0bea1 -->