package echiquier;

public class tour extends piece {
	 private String nom ;
	 private int idpiece ;
	 private int idDeLaPiece ;
	public tour(int xP, int yP, int idC ,int idP , int iddlP) {
		super(xP,  yP,  idC) ; 
		this.idpiece = idP ;
		this.nom = "tour" ;
		this.idDeLaPiece = iddlP ;
	}
	
    /**
		*recupere la valeur de la variable nom
		*/
	public String getNom() {
		return nom;
	}
	
   /**
		*modifie la valeur de la variable nom
		*/
	public void setNom(String nom) {
		this.nom = nom;
	}
	
    /**
		*recupere la valeur de la variable 
		*@return idpiece
		*/
	public int getIdpiece() {
		return idpiece;
	}
	
   /**
		*modifie la valeur de la variable idpiece
		*@param idpiece
		*/
	public void setIdpiece(int idpiece) {
		this.idpiece = idpiece;
	}
	
   /**
		*recupere la valeur de la variable idDeLaPiece
		*/
	public int getIdDeLaPiece() {
		return idDeLaPiece;
	}
	
  /**
		*modifie la valeur de la variable idDeLaPiece
		*@param idDeLaPiece
		*/
	public void setIdDeLaPiece(int idDeLaPiece) {
		this.idDeLaPiece = idDeLaPiece;
	}
  /**
		*retourne la valeur la position de la piece
		*/
	public String position (){
		String c = "on a pour x = "+this.getxP() +"et pour y "+ this.getyP() ;
		return c ;
	}
	
	
  /**
		*met le roi en echec lorsqu'il est menacé
		*@param x, y la position en abcysse et en ordonée de la piece 
		*@param ech1 echiquier
		*/
	public boolean metEnEchec(int x, int y , echiquier ech1){
		if (this.simulationdepEchec(x, y, ech1) == true){
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].getIdC() != this.getIdC() )){ 
			         return true  ; 
			      }				
		     }
		}      
		
		return false ;
	}
	
  /**
		*mise en situation d echec 
		*@param x, y la position en abcysse et en ordonée de la piece 
		*@param ech1 echiquier
		*/	
	public boolean simulationdepEchec(int x , int y , echiquier ech1){
		/*verifie si la piece sort pas du plateau*/
		if(x == 0  && y ==  0 ){
			return false ;
		}
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; }
		if (this.isEnVie() == false )
		  { return false ; }
		if(x * y != 0  )
		{return false ; }
	
		if(x == 0 && y > 1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		
		if(x == 0 && y < -1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		if(x < -1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		
		
		if(x > 1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		return true ; 
		
	}
  /**
		*verifie que le piece puisse aller a la case voulue(pas deja occupée)
		*@param x, y la position en abcysse et en ordonée de la piece 
		*@param ech1 echiquier
		*/
	public boolean simulationdep(int x , int y , echiquier ech1){
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; }
		if (this.isEnVie() == false )
		  { return false ; }
		if(x * y != 0  )
		{return false ; }

		if(x == 0 && y > 1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		
		
		
		if(x == 0 && y < -1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		if(x < -1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		
		
		if(x > 1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		if(x*y == 0 ){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() == this.getIdC() )){
			         return false ; 
			      }				
				}
				for(int i = 16 ; i <=19  ; i++ ){
				      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for(int i = 24 ; i <=27  ; i++ ){
				      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i =28  ; i <=29  ; i++ ){
				      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true &&  ech1.reine[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for(int i = 30 ; i <=31  ; i++ ){
				      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true  )){
				         return false ; 
				      }				
					}
		}
		return true ;
	}
  /**
  verifie si le roi peut se déplacer sur la case (x;y)- echec ou non
	*@param x, y
	*@param ech1
  */
	public boolean simulationPourRdep(int x , int y , echiquier ech1){
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; }
		if (this.isEnVie() == false )
		  { return false ; }
		if(x * y != 0  )
		{return false ; }
		for (int i = 30 ; i<= 31 ; i++){
			 if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) )){
		         return false ; 
		      }				
		}
		
		
		if(x == 0 && y > 1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  
		  }
		
		if(x == 0 && y < -1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			 
		  }	
		if(x < -1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			 
		  }	
		
		
		if(x > 1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			 
		  }
		if(x*y == 0 ){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() == this.getIdC() )){
			         return false ; 
			      }				
				}
				for(int i = 16 ; i <=19  ; i++ ){
				      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for(int i = 24 ; i <=27  ; i++ ){
				      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i =28  ; i <=29  ; i++ ){
				      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true &&  ech1.reine[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for (int i = 30 ; i<= 31 ; i++){
					 if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true &&  ech1.roi[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
				}
				
		}
		return true ;
	}
	
	
  /**
		*verifie que la piece puisse se déplacer sur une case
		*@param x, y la position en abcysse et en ordonée de la piece 
		*@param ech1 echiquier
		*/		
	public boolean deplacementvalide(int x , int y , echiquier ech1) {
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		/*verifie si c'est bon son tour et qu'il peux bouger*/
		if( joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false || this.isEnVie() ==  false )
		  { return false ;}
		/*verifie si le deplacement est bon pour faire une case*/
		if(x * y != 0  )
		{return false ; }
		
		if(x == 0 && y > 1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<y ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		
		
		
		if(x == 0 && y < -1){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+j) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+j) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+j) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+j) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+j) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>y ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+j) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		if(x < -1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = -1 ; j>x ; j--){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }	
		  }	
		
		
		if(x > 1 && y == 0){
			  for(int i = 0 ; i <=15  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ j && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
			      }
			  }
			  for(int i = 16 ; i <=19  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
				  if((ech1.fou[i][0].getxP() == this.getxP()+ j && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
				      return false ; 
				   }
				  }
			   }
			  for(int i = 20 ; i <=23  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ j && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 24 ; i <=27  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ j && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 28 ; i <=29  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ j && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
			  for(int i = 30 ; i <=31  ; i++ ){
				  for(int j = 1 ; j<x ; j++){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ j && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			  }
		  }
		if(x*y == 0 ){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() == this.getIdC() )){
			         return false ; 
			      }				
				}
				for(int i = 16 ; i <=19  ; i++ ){
				      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for(int i = 24 ; i <=27  ; i++ ){
				      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() == this.getIdC())){
				         return false ; 
				      }				
					}
				for(int i =28  ; i <=29  ; i++ ){
				      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true &&  ech1.reine[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
				for(int i = 30 ; i <=31  ; i++ ){
				      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true && ech1.roi[i][0].getIdC() == this.getIdC() )){
				         return false ; 
				      }				
					}
		}
		

		return true ;
	}
	/**
	 effectue deplacement d'une piece
	 @param x, y position de la piece
	 @param ech1 echiquier 
	*/
	public void deplacement(int x , int y , echiquier ech1){
		if (this.deplacementvalide(x , y , ech1) ==  true ){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() != this.getIdC() )){
			          ech1.pion[i][0].setxP(20); 
			          ech1.pion[i][0].setPeuxBouger(false);
			          ech1.pion[i][0].setyP(20);
			          ech1.pion[i][0].setEnVie(false);
			          
			      }				
				}
		    for(int i = 16 ; i <=19  ; i++ ){
				      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() != this.getIdC())){
				    	  ech1.fou[i][0].setxP(20); 
				          ech1.fou[i][0].setPeuxBouger(false);
				          ech1.fou[i][0].setyP(20);
				          ech1.fou[i][0].setEnVie(false);
				      }				
					}
			for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() != this.getIdC() )){
				    	  ech1.cavaliers[i][0].setxP(20); 
				          ech1.cavaliers[i][0].setPeuxBouger(false);
				          ech1.cavaliers[i][0].setyP(20);
				          ech1.cavaliers[i][0].setEnVie(false);
				      }				
					}
			for(int i = 24 ; i <=27  ; i++ ){
				      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() != this.getIdC())){
				    	  ech1.tour[i][0].setxP(20); 
				          ech1.tour[i][0].setPeuxBouger(false);
				          ech1.tour[i][0].setyP(20);
				          ech1.tour[i][0].setEnVie(false);
				      }				
					}
			for(int i =28  ; i <=29  ; i++ ){
				      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true &&  ech1.reine[i][0].getIdC() != this.getIdC() )){
				    	  ech1.reine[i][0].setxP(20); 
				          ech1.reine[i][0].setPeuxBouger(false);
				          ech1.reine[i][0].setyP(20);
				          ech1.reine[i][0].setEnVie(false);
				      }				
					}
			this.setxP(this.getxP() + x);
			this.setyP(this.getyP() + y);
			joueur.setCompterebour(joueur.getCompterebour() + 1);
			for(int m = -7 ; m<=7 ; m++ ){
				for(int j = -7 ; j<=7 ; j++){
					if(this.metEnEchec(m, j, ech1)== true ){
						for(int i = 0 ; i <=15  ; i++ ){
						      if((ech1.pion[i][0].getIdC() != this.getIdC() )){
						          ech1.pion[i][0].setPeuxBouger(false);
						      }				
							}
					    for(int i = 16 ; i <=19  ; i++ ){
							      if(( ech1.fou[i][0].getIdC() != this.getIdC())){
							          ech1.fou[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i = 20 ; i <=23  ; i++ ){
							      if(( ech1.cavaliers[i][0].getIdC() != this.getIdC() )){
							          ech1.cavaliers[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i = 24 ; i <=27  ; i++ ){
							      if(( ech1.tour[i][0].getIdC() != this.getIdC())){
							    	 
							          ech1.tour[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i =28  ; i <=29  ; i++ ){
							      if((ech1.reine[i][0].getIdC() != this.getIdC() )){
							          ech1.reine[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i =30  ; i <=31  ; i++ ){
						      if((ech1.roi[i][0].getIdC() != this.getIdC() )){
						          ech1.roi[i][0].setEchec(1);
						      }				
							}
					}
				}
			}
			}
		}
		/**verifie le deplacement d une piece et si il met le roi en echec
		 @param x, y position de la piece
		 @param ech1 echiquier 
		*/
	public boolean verifdeplacementEchec(int x , int y , echiquier ech1){
		if(this.simulationdep(x, y, ech1) ==  true && joueur.getCompterebour()%2 == this.getIdC()){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() != this.getIdC() )){
			          for(int j = -7 ; j<=7 ; j++){
			        	  for(int f = -7 ; f<=7 ; f++){
			        		  if(ech1.pion[i][0].metEnEchec(j, f, ech1)== true ){
			        			  return true ;
			        		  }
			        	  }
			          }
			      }				
				}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() != this.getIdC() )){
			          for(int j = -7 ; j<=7 ; j++){
			        	  for(int f = -7 ; f<=7 ; f++){
			        		  if(ech1.fou[i][0].metEnEchec(j, f, ech1)== true ){
			        			  return true ;
			        		  }
			        	  }
			          }
			      }				
				}
			
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() != this.getIdC() )){
			          for(int j = -7 ; j<=7 ; j++){
			        	  for(int f = -7 ; f<=7 ; f++){
			        		  if(ech1.tour[i][0].metEnEchec(j, f, ech1)== true ){
			        			  return true ;
			        		  }
			        	  }
			          }
			      }				
				}
			for(int i = 28 ; i <=29  ; i++ ){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true && ech1.reine[i][0].getIdC() != this.getIdC() )){
			          for(int j = -7 ; j<=7 ; j++){
			        	  for(int f = -7 ; f<=7 ; f++){
			        		  if(ech1.reine[i][0].metEnEchec(j, f, ech1)== true ){
			        			  return true ;
			        		  }
			        	  }
			          }
			      }				
				}
		   
			for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() != this.getIdC() )){
				    	  for(int j = -7 ; j<=7 ; j++){
				        	  for(int f = -7 ; f<=7 ; f++){
				        		  if(ech1.cavaliers[i][0].metEnEchec(j, f, ech1)== true ){
				        			  return true ;
				        		  }
				        	  }
				          }
				      }				
					}
			
			
			for(int i = 16  ; i <=19  ; i++ ){
				  for(int m = -7 ; m<=7 ; m++ ){
					for(int j = -7 ; j<=7 ; j++){
						if(ech1.fou[i][0].metEnEchec(m, j, ech1)== true ){
							if (m<0 && j<0){
								for(int l = 0 ; l>= m ; l--){
									for(int o = 0 ; o>=j ; o--){
										if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.fou[i][0].getxP() + l ==  this.getxP() + x && ech1.fou[i][0].getyP() + o == this.getyP()+y && ech1.fou[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m>0 && j<0){
								for(int l = 0 ; l <= m ; l++){
									for(int o = 0 ; o>=j ; o--){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.fou[i][0].getxP() + l ==  this.getxP() + x && ech1.fou[i][0].getyP() + o == this.getyP()+y && ech1.fou[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m>0 && j>0){
								for(int l = 0 ; l<= m ; l++){
									for(int o = 0 ; o<=j ; o++){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.fou[i][0].getxP() + l ==  this.getxP() + x && ech1.fou[i][0].getyP() + o == this.getyP()+y && ech1.fou[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m<0 && j>0){
								for(int l = 0 ; l>= m ; l--){
									for(int o = 0 ; o<=j ; o++){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.fou[i][0].getxP() + l ==  this.getxP() + x && ech1.fou[i][0].getyP() + o == this.getyP()+y && ech1.fou[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							}
						}
					}
				  }
				
			for(int i = 24  ; i <=27  ; i++ ){
				  for(int m = -7 ; m<=7 ; m++ ){
					for(int j = -7 ; j<=7 ; j++){
						if(ech1.tour[i][0].metEnEchec(m, j, ech1)== true ){
							if (m<0 && j==0){
								for(int l = 0 ; l>m ; l--){
									if(ech1.tour[i][0].getxP() + l ==  this.getxP() + x && ech1.tour[i][0].getyP() + j == this.getyP()+y && ech1.tour[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m>0 && j==0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.tour[i][0].getxP() + l ==  this.getxP() + x && ech1.tour[i][0].getyP() + j == this.getyP()+y && ech1.tour[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m==0 && j<0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.tour[i][0].getxP() + l ==  this.getxP() + x && ech1.tour[i][0].getyP() + j == this.getyP()+y && ech1.tour[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m==0 && j>0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.tour[i][0].getxP() + l ==  this.getxP() + x && ech1.tour[i][0].getyP() + j == this.getyP()+y && ech1.tour[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							}
						}
					}
				  }
			for(int i = 28  ; i <=29  ; i++ ){
				  for(int m = -7 ; m<=7 ; m++ ){
					for(int j = -7 ; j<=7 ; j++){
						if(ech1.reine[i][0].metEnEchec(m, j, ech1)== true ){
							if (m<0 && j<0){
								for(int l = 0 ; l>= m ; l--){
									for(int o = 0 ; o>=j ; o--){
										if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + o == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m>0 && j<0){
								for(int l = 0 ; l <= m ; l++){
									for(int o = 0 ; o>=j ; o--){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + o == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m>0 && j>0){
								for(int l = 0 ; l<= m ; l++){
									for(int o = 0 ; o<=j ; o++){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + o == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m<0 && j>0){
								for(int l = 0 ; l>= m ; l--){
									for(int o = 0 ; o<=j ; o++){
                                        if(Math.abs(l)* Math.abs(o) == 1 ){
											if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + o == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
												return true ;
											}
										}
									}
								}
							}
							if (m<0 && j==0){
								for(int l = 0 ; l>m ; l--){
									if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + j == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m>0 && j==0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + j == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m==0 && j<0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + j == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
							if (m==0 && j>0){
                                for(int l = 0 ; l>m ; l--){
									if(ech1.reine[i][0].getxP() + l ==  this.getxP() + x && ech1.reine[i][0].getyP() + j == this.getyP()+y && ech1.reine[i][0].getIdC() != this.getIdC() ){
										return true ;
									}
								}
							}
						
						}
					}
				  }
				}
		}
		
		return false ;
	}
	/**
	deplace une piece lorsque le roi est en echec
	@param x, y position de la piece
	@param ech1 echiquier
	*/
	public void deplacementEnEchec(int x , int y , echiquier ech1){
		if (verifdeplacementEchec(x , y , ech1) == true ){
			for(int i = 0 ; i <=15  ; i++ ){
			      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true && ech1.pion[i][0].getIdC() != this.getIdC() )){
			          ech1.pion[i][0].setxP(20); 
			          ech1.pion[i][0].setPeuxBouger(false);
			          ech1.pion[i][0].setyP(20);
			          ech1.pion[i][0].setEnVie(false);
			          
			      }				
				}
		    for(int i = 16 ; i <=19  ; i++ ){
				      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true && ech1.fou[i][0].getIdC() != this.getIdC())){
				    	  ech1.fou[i][0].setxP(20); 
				          ech1.fou[i][0].setPeuxBouger(false);
				          ech1.fou[i][0].setyP(20);
				          ech1.fou[i][0].setEnVie(false);
				      }				
					}
			for(int i = 20 ; i <=23  ; i++ ){
				      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true && ech1.cavaliers[i][0].getIdC() != this.getIdC() )){
				    	  ech1.cavaliers[i][0].setxP(20); 
				          ech1.cavaliers[i][0].setPeuxBouger(false);
				          ech1.cavaliers[i][0].setyP(20);
				          ech1.cavaliers[i][0].setEnVie(false);
				      }				
					}
			for(int i = 24 ; i <=27  ; i++ ){
				      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true && ech1.tour[i][0].getIdC() != this.getIdC())){
				    	  ech1.tour[i][0].setxP(20); 
				          ech1.tour[i][0].setPeuxBouger(false);
				          ech1.tour[i][0].setyP(20);
				          ech1.tour[i][0].setEnVie(false);
				      }				
					}
			for(int i =28  ; i <=29  ; i++ ){
				      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true &&  ech1.reine[i][0].getIdC() != this.getIdC() )){
				    	  ech1.reine[i][0].setxP(20); 
				          ech1.reine[i][0].setPeuxBouger(false);
				          ech1.reine[i][0].setyP(20);
				          ech1.reine[i][0].setEnVie(false);
				      }				
					}
			this.setxP(this.getxP() + x);
			this.setyP(this.getyP() + y);
			for(int j = 30  ; j<=31 ; j++){
				if(ech1.roi[j][0].getEchec() == 1 && this.getIdC() == ech1.roi[j][0].getIdC() ){
					for(int i = 0 ; i <=15  ; i++ ){
					      if((ech1.pion[i][0].getIdC() == this.getIdC() )){
					          ech1.pion[i][0].setPeuxBouger(true);
					      }				
						}
				    for(int i = 16 ; i <=19  ; i++ ){
						      if(( ech1.fou[i][0].getIdC() == this.getIdC())){
						          ech1.fou[i][0].setPeuxBouger(true);
						      }				
							}
					for(int i = 20 ; i <=23  ; i++ ){
						      if(( ech1.cavaliers[i][0].getIdC() == this.getIdC() )){
						          ech1.cavaliers[i][0].setPeuxBouger(true);
						      }				
							}
					for(int i = 24 ; i <=27  ; i++ ){
						      if(( ech1.tour[i][0].getIdC() == this.getIdC())){
						    	 
						          ech1.tour[i][0].setPeuxBouger(true);
						      }				
							}
					for(int i =28  ; i <=29  ; i++ ){
						      if((ech1.reine[i][0].getIdC() == this.getIdC() )){
						          ech1.reine[i][0].setPeuxBouger(true);
						      }				
							}
					for(int i =30  ; i <=31  ; i++ ){
					      if((ech1.roi[i][0].getIdC() == this.getIdC() )){
					          ech1.roi[i][0].setEchec(0);
					      }				
						}
				}
			}
			joueur.setCompterebour(joueur.getCompterebour() + 1);
			for(int m = -7 ; m<=7 ; m++ ){
				for(int j = -7 ; j<=7 ; j++){
					if(this.metEnEchec(m, j, ech1)== true ){
						for(int i = 0 ; i <=15  ; i++ ){
						      if((ech1.pion[i][0].getIdC() != this.getIdC() )){
						          ech1.pion[i][0].setPeuxBouger(false);
						      }				
							}
					    for(int i = 16 ; i <=19  ; i++ ){
							      if(( ech1.fou[i][0].getIdC() != this.getIdC())){
							          ech1.fou[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i = 20 ; i <=23  ; i++ ){
							      if(( ech1.cavaliers[i][0].getIdC() != this.getIdC() )){
							          ech1.cavaliers[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i = 24 ; i <=27  ; i++ ){
							      if(( ech1.tour[i][0].getIdC() != this.getIdC())){
							    	 
							          ech1.tour[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i =28  ; i <=29  ; i++ ){
							      if((ech1.reine[i][0].getIdC() != this.getIdC() )){
							          ech1.reine[i][0].setPeuxBouger(false);
							      }				
								}
						for(int i =30  ; i <=31  ; i++ ){
						      if((ech1.roi[i][0].getIdC() != this.getIdC() )){
						          ech1.roi[i][0].setEchec(1);
						      }				
							}
					}
				}
			}
			}
			
		}
	
}
