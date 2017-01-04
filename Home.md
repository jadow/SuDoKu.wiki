Welcome to the SuDoKu wiki!



bool trySolve(i, j)
{
    if(solved)
        return true;
        
    elseif(!getNumber)
    {
        while(numbers are not exhausted)
        {
            if(!fill(i, j))
                continue;
                
            getNext(i, j)
            if(trySolve(i, j))
                return true;
                
            unfill(i, j)
        }
        return false;
    }
    else
    {
        getNext(i, j)
        return trySolve(i, j)
    }       
}