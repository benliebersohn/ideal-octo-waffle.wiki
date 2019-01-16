Elev is sorted by elevation , highest first
sorted visited greatest to least = {outlet, neighbors(outlet) visited outID:, outPoint:}
pits = []
waterway = []
while len(elev) is not 0:
    current = elev.pop()
    if current in visited: 
        add_neighbor()
        add_current_to_waterway()
    else: 
        add_neighbor()
        add_current_to_pits()

post conditions: elev is empty
pits = pointID that are not in waterway
waterway = pointID that are in waterway 
pits union waterway is visited
visited = all