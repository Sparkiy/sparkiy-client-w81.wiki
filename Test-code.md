### Shapes

    function Draw()
        line(100, 50, 300, 125)
        rect(100, 150, 200, 100)
        square(100, 300, 100)
        ellipse(150, 525, 50, 80)
        circle(150, 525, 50)
    end

### Shapes with style

    function Draw()
        stroke(1, 0, 0)
        strokeSize(10)
        line(100, 50, 300, 125)

        stroke(0, 1, 0)
        strokeSize(5)
        rect(100, 150, 200, 100)

        stroke(1, 0, 1)
        strokeSize(5)
        fill(1, 1, 0)
        square(100, 300, 100)

        stroke(0, 0.5, 1)
        strokeSize(4)
        fill(1, 1, 1)
        ellipse(150, 525, 50, 80)

        noFill()
        stroke(0, 0, 0.5)
        strokeSize(4)
        circle(150, 525, 50)
    end

### Text

    function Draw()
        text("Hello from sparkiy", 100, 100)
    
        fontColor(0, 0.3, 1)
        text("Hello from sparkiy", 100, 130)
    
        font("Castellar")
        fontSize(92)
        fontColor(1, 0.3, 0)
        text("Hello from sparkiy", 100, 160)
    end