// CreatePath uses a Depth-first traversal

import java.util.*;
import java.awt.Point;
import java.util.LinkedList;

public class YourMazeWithPath2 
{       
    private InputGraphicMaze2 maze;
    private int R, C; 
    private int[][] V;

    public YourMazeWithPath2() 
    {       
        // an R rows x C columns maze
        maze = new InputGraphicMaze2();
        R=maze.Rows(); C=maze.Cols();
        V = new int[R + 1][C + 1];
        // Path holds the cells of the path
        LinkedList<Point> Path = new LinkedList<Point>();
        // Create the path
        CreatePath(maze, 1, 1, R, C, Path);
        // show the path in the maze
        maze.showPath(Path);
    }

    // Creates the path through maze, starting at cell (srow, scol)
    // and ending at cell (erow and ecol),  in L
    public boolean CreatePath(InputGraphicMaze2 maze,      
       int srow, int scol, int erow, int ecol, LinkedList<Point> L)
    {
        boolean value = true;
        V[srow][scol] = 1;
        L.add(new Point(srow,scol));
        if ((srow != erow) || (scol != ecol)){
            value = false;
            if ((srow > 1) && (V[srow - 1][scol] != 1) && (maze.can_go(srow, scol, 'U'))) {
                value = CreatePath(maze, srow-1, scol, erow, ecol, L);
            }
            if (!value && (scol < C) && (V[srow][scol + 1] != 1) && (maze.can_go(srow, scol, 'R'))) {
                value = CreatePath(maze, srow, scol+1, erow, ecol, L);
            }
            if (!value && (srow < R) && (V[srow + 1][scol] != 1) && (maze.can_go(srow, scol, 'D'))) {
                value = CreatePath(maze, srow+1, scol, erow, ecol, L);
            }
            if (!value && (scol > 1) && (V[srow][scol - 1] != 1) && (maze.can_go(srow, scol, 'L'))) {
                value = CreatePath(maze, srow, scol-1, erow, ecol, L);
            }
        }
        if (!value) L.removeLast();
        return value;
    }

    public static void main(String[] args) 
        {new YourMazeWithPath2();}
}
