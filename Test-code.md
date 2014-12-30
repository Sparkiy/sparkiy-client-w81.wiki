### Script template

```lua
function Created()

end

function Started()

end

function Draw()

end

function Touched(type, x, y)

end

function Stopped()

end
```

### Shapes

```lua
function Draw()
    line(100, 50, 300, 125)
    rect(100, 150, 200, 100)
    square(100, 300, 100)
    ellipse(150, 525, 50, 80)
    circle(150, 525, 50)
end
```

### Shapes with style

```lua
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
```

### Text

```lua
function Draw()
    text("Hello from sparkiy", 100, 100)
    
    fontColor(0, 0.3, 1)
    text("Hello from sparkiy", 100, 130)
  
    font("Castellar")
    fontSize(92)
    fontColor(1, 0.3, 0)
    text("Hello from sparkiy", 100, 160)
end
```

### Transform push/pop

```lua
function Draw()
    -- Test push&pop
    translate(100, 100)
    rect(0, 0, 100, 100)
    pushTransform()
    resetTransform()
    rect(0, 0, 100, 100)
    popTransform()
    rect(100, 100, 100, 100)
    translate(100, 100)
    rect(100, 100, 100, 100)
    
    -- Test save
    saveTransform("test")

    -- Check if we are at 0
    resetTransform()
    rect(200, 0, 100, 100)

    -- Test load
    loadTransform("test")
    translate(0, 200)
    rect(0, 0, 100, 100)
end
```

### Style push/pop

```lua
function Draw()
    -- Test push&pop with reset
    stroke(0, 1, 0.8)
    pushStyle()
    resetStyle()
    rect(0, 0, 50, 50)
    popStyle()
    rect(75, 0, 50, 50)
    
    saveStyle("test")
    resetStyle()
    rect(0, 75, 50, 50)
    loadStyle("test")
    rect(75, 75, 50, 50)
end
```

### Touch/Mouse 

```lua
x = 0
y = 0

function Draw()
	circle(x, y, 50)
end

function Touched(a, b, c)
	x = b
	y = c
end
```

### FPS counter

```lua
fps = 0
fpsdelta = 0
lastdelta = 0
realfps = 0
function Draw()
    text(DELTA, 100, 100)
    fps = fps + 1
    text(fps, 100, 120)
    fpsdelta = fpsdelta + (DELTA - lastdelta)
    text(fpsdelta, 100, 140)
    if fpsdelta > 1000 then 
        fpsdelta = fpsdelta - 1000
        realfps = fps
        fps = 0
    end
    text(realfps, 100, 160)
    lastdelta = DELTA
end
```
