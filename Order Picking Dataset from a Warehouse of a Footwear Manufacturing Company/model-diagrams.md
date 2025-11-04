::: mermaid


graph LR

    PickList[Pick List] -- input --> ILP[Minimum Set Cover Solver using PuLP] -- output --> MinShelves[Min list of shelves<br />to visit to get all items in Pick List]
    MinShelves -- input --> TSP[Travelling Salesman Solver using Google ] 
    StorageStrategy[Storage Strategy] -- input --> ILP     
    TSP -- uses --> CreateDistanceMatrix[Create Distance Matrix]

    TSP -- output --> ShortestRoute[Shortest route to visit all necessary shelves]


   %% ShortestRouteDistance -- input --> Time[Compute Time to traverse route] -- output --> TimeTaken[Time Taken]

    TSP -- output ------> ShortestRouteDistance[Distance of shortest route to visit all necessary shelves] --> FinalResult[Final Result]

    TSP -- uses --> Dist
    A[Location A] --input --> Dist[Route Distance function]
    B[Location B] --input--> Dist
    Dist -- output--> DistBetween[Distance between<br />Storage locations A and B]
    
    %%style MinShelves fill:#e1f5fe,color:#000000

classDef default font-size:18px
:::
