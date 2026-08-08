<!Doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width,initial-scale=1.0">
    </head>
<body>
    <form action="/action.php"></form>
    <input type="text" placeholder="Type Something Here">
    <br><br>

    <h3>Select your class below:</h3>
    <label for="101">
        <input type="radio" value="Class XI" name="class" id="101"> Class XI
    </label>
    <br><br>
    <label for="102">
        <input type="radio" value="Class XII" name="class" id="102"> Class XII
    </label>

    <br><br>
    <label>
    <input type="text" placeholder="Username">
</label>
<br><br>
<label>
    <input type="text" placeholder="Password">
</label>

<br><br>
<Subject Selection></Subject>

<label for="phy">
    <input type="checkbox" value="'phy" name="subject" id="101"> physics
</label>

<br><br>

<label for="chem">
    <input type="checkbox" value="'Chem" name="subject" id="102"> Chemistry
</label>

<br><br>
<label for="CS">
    <input type="checkbox" value="'cs" name="subject" id="103"> CS
</label>


<br><br>
Select your city:
<Select name="city">
    <option value="Delhi">Delhi</option>
    <option value="Lucknow">Lucknow</option>
    <option value="Kerala">Kerala</option>
    <option value="Goa">Goa</option>
    <option value="Meghalaya">Meghalaya</option>
</Select>


<br><br>

<textarea name="feedback" id="101" placeholder="Please give your valuable feedback here." rows="5"></textarea>

<input type="submit" value="submit">

<iframe width="560" height="315" src="https://www.youtube.com/embed/HcOc7P5BMi4?si=mEUbCAjQaHixw2HR" title="Youtube video player" frameborder="0" allow="accelerometer-clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>

</body>

</html>