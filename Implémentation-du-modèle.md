`/**
 * 
 */
package Echec;

  import java.util.Arrays;

  /**
   * @author Utilisateur
   *
   */
  public class echiquier {
    
    private int Xmin ; /*le Xminimal à attribuer à l'échiquier */
    private int Xmax ; /*le Xmaximal à attribuer à l'échiquier */
    private int Ymax ; /*le Ymaximal à attribuer à l'échiquier */
    private int Ymin ; /*le Yminimal à attribuer à l'échiquier */
    private String [][] piece = {
    
             /* nom + couleur + iddelapiece , joueur , en vie , x , y */
             {"pionn0" , "0" , "true"  , "0" , "1" } ,
             {"pionb1" , "0" , "true"  , "1" , "1" },
             {"pionb2" , "0" , "true"  , "2" , "1" },
             {"pionb3" , "0" , "true"  , "3" , "1" },
             {"pionb4" , "0" , "true"  , "4" , "1" },
             {"pionb5" , "0" , "true"  , "5" , "1" },
             {"pionb6" , "0" , "true"  , "6" , "1" },
             {"pionb7" , "0" , "true"  , "7" , "1" },
             {"tourb8" , "0" , "true"  , "0" , "0" } ,
             {"tourb9" , "0" , "true"  , "7" , "0" } ,
             {"cavalierb10" , "0" , "true"  , "1" , "0" } ,
             {"cavalierb11" , "0" , "true"  , "6" , "0" } ,
             {"foub12" , "0" , "true"  , "2" , "0" } ,
             {"foub13" , "0" , "true"  , "5" , "0" } ,
             {"reineb14" , "0" , "true"  , "3" , "0" } ,
             {"roib15" , "0" , "true"  , "4" , "0" } ,
             {"pionn16" , "1" , "true"  , "0" , "6" },
             {"pionn17" , "1" , "true"  , "1" , "6" },
             {"pionn18" , "1" , "true"  , "2" , "6" },
             {"pionn19" , "1" , "true"  , "3" , "6" },
             {"pionn20" , "1" , "true"  , "4" , "6" },
             {"pionn21" , "1" , "true"  , "5" , "6" },
             {"pionn22" , "1" , "true"  , "6" , "6" },
             {"pionn23" , "1" , "true"  , "7" , "6" },
             {"tourn24" , "1" , "true"  , "0" , "7" } ,
             {"tourn25" , "1" , "true"  , "7" , "7" } ,
             {"cavaliern26" , "1" , "true"  , "1" , "7" } ,
             {"cavaliern27" , "1" , "true"  , "6" , "7" } ,
             {"foun28" , "1" , "true"  , "2" , "7" } ,
             {"foun29" , "1" , "true"  , "5" , "7" } ,
             {"reinen30" , "1" , "true"  , "3" , "7" } ,
             {"roin31" , "1" , "true"  , "4" , "7" } 
            } ;
    
    
    /**
     * permet de retourne le Xmin 
     * @return Xmin 
     */
    public int getXmin() {
      return Xmin;
    }


    /**
     *  permet de modifier le Xmin 
     * @param xm (qui est le Xminimal qu'on veux mettre)
     */
    public void setXmin(int xm) {
      Xmin = xm;
    }


    /**
     *  permet de retourne le Xmax
     * @return Xmax 
     */
    public int getXmax() {
      return Xmax;
    }


    /**
     * permet de modifier le Xmax
     * @param xma (qui est le Xmaximal qu'on veux mettre)
     */
    public void setXmax(int xma) {
      Xmax = xma;
    }


    /**
     * permet de retourne le Ymax
     * @return Ymax 
     */
    public int getYmax() {
      return Ymax;
    }


    /**
     * permet de modifier le Ymax
     * @param yma (qui est le Ymaximal qu'on veux mettre)
     */
    public void setYmax(int yma) {
      Ymax = yma;
    }


    /**
     * permet de retourne le Ymin
     * @return Ymin
     */
    public int getYmin() {
      return Ymin;
    }


    /**
     * permet de modifier le Ymin
     * @param ymi (qui est le Yminimal qu'on veux mettre ) 
     */
    public void setYmin(int ymi) {
      Ymin = ymi;
    }


    /** 
     * permet de retourne une piece ainsi que son attribut qu'on recherche 
     * @param x (la piece cherche) , y (le paramétre chercher) 
     * @return piece (la piece avec ses attribues) 
     */
    public String getPiece(int x ,int y) {
      String j = piece[x][y] ;
      return  j ;
    }


    /**
     * permet de modifier ou rajouter une piece . 
     * @param pi
     */
    public void setPiece(String[][] pi) {
      piece = pi;
    }
    /*
     *construteur d'un echiquier basique  
     */
      public echiquier (){
        this.Xmin = 0 ;
        this.Xmax = 7 ;
        this.Ymin = 0 ;
        this.Ymax = 7 ;
         } 

    /**
     * @param args
     */
    public static void main(String[] args) {
      // TODO Auto-generated method stub
         echiquier ech1 = new echiquier() ;
         System.out.println(ech1.getPiece(31, 0));
    }

  }`