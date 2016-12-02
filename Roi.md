package echiquier;

public class roi extends piece {

	 private String nom ;
	 private int idpiece ;
	 private int idDeLaPiece ;
	 private int echec ;
	 private int echecetmath ;
	 
	 public roi(int xP, int yP, int idC ,int idP , int iddlP) {
		super(xP,  yP,  idC) ; 
		this.idpiece = idP ;
		this.nom = "roi" ;
		this.idDeLaPiece = iddlP ;
		this.echec = 0 ;
		this.echecetmath = 0 ;
	}
	
  /**
	*recupere la valeur de la variable nom
	*/
	public String getNom() {
		return nom;
	}
	
  /**
	*modifie la valeur de la variable nom
	@param nom
	*/
	public void setNom(String nom) {
		this.nom = nom;
	}
  /**
	*recupere la valeur de la variable idpiece
	*/
	public int getIdpiece() {
		return idpiece;
	}
  /**
	*modifie la valeur de la variable idpiece
	@param idpiece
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
	*modifie la valeur de la variable idDeLapiece
	@param idDeLaPiece
	*/
	public void setIdDeLaPiece(int idDeLaPiece) {
		this.idDeLaPiece = idDeLaPiece;
	}
	
  /**
	*recupere la posotion de la piece 
	*/	
	public String position (){
		String c = "on a pour x = "+this.getxP() +"et pour y "+ this.getyP() ;
		return c ;
	}
	
    /**
		*verifie que le deplacement mette ou non le roi en echec
		@param x, y position de la piece
		*@param ech1 echiquier 
		*/	
	public boolean deplacementvalide(int x , int y , echiquier ech1) {
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		/*verifie si c'est bon son tour et qu'il peux bouger*/
		if( joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false  )
		  { return false ;}
		/*verifie si le deplacement est bon pour faire une case*/
		if(x==0 && y == 0 ){
			return false ;
		}
		if(x>1 || y > 1 || x<-1 || y<-1  )
		{return false ; }
		for(int i = 0 ; i <=7  ; i++ ){
		      if((ech1.pion[i][0].getxP() +1  == this.getxP() + x   || ech1.pion[i][0].getxP() -1 ==  this.getxP() + x ) && ech1.pion[i][0].getyP() +1  == this.getyP()+ y && ech1.pion[i][0].getIdC() !=  this.getIdC() ){
		         return false ; 
		      }				
		}
		for(int i = 8 ; i <=15  ; i++ ){
		      if((ech1.pion[i][0].getxP() +1  == this.getxP() + x   || ech1.pion[i][0].getxP() -1 ==  this.getxP() + x ) && ech1.pion[i][0].getyP() - 1  == this.getyP()+ y && ech1.pion[i][0].getIdC() !=  this.getIdC() ){
		         return false ; 
		      }				
		}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].simulationPourRdep((this.getxP()+x)- ech1.fou[i][0].getxP(), (this.getyP()+y)-ech1.fou[i][0].getyP(), ech1)) == true && ech1.fou[i][0].getIdC() != this.getIdC()){
			         return false ; 
			      }				
				}
			for(int i = 20 ; i <=23  ; i++ ){
			      if((ech1.cavaliers[i][0].simulationPourRdep((this.getxP()+x)- ech1.cavaliers[i][0].getxP(), (this.getyP()+y)-ech1.cavaliers[i][0].getyP(), ech1) && ech1.cavaliers[i][0].getIdC() != this.getIdC()) == true){
			         return false ; 
			      }				
				}
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].simulationPourRdep((this.getxP()+x)- ech1.tour[i][0].getxP(), (this.getyP()+y)-ech1.tour[i][0].getyP(), ech1)) == true && ech1.tour[i][0].getIdC() != this.getIdC()){
			         return false ; 
			      }				
				}
			for(int i =28  ; i <=29  ; i++ ){
			      if(ech1.reine[i][0].simulationPourRdep((this.getxP()+x)- ech1.reine[i][0].getxP(), (this.getyP()+y)-ech1.reine[i][0].getyP(), ech1) == true && ech1.reine[i][0].getIdC() != this.getIdC()){
			         return false ; 
			      }				
				}
			for(int i =30  ; i <=31  ; i++ ){
			     for(int j = -1 ; j<=1 ; j++){
			    	 for(int f = -1 ; f<= 1 ; f++){
			    		 if(ech1.roi[i][0].getxP() + j   == this.getxP() + x  && ech1.roi[i][0].getyP() + f  == this.getyP()+ y && ech1.roi[i][0].getIdC() !=  this.getIdC() ){
					         return false ; 
					      }				
			    	 }
			     }
			}				
			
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
		return true ;
	}
    /**
		deplace la piece 
		@param x, y position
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
			if(this.getEchec() == 1){
				this.setEchec(0);
				}
			}
	}
	
	
    /**
		*verifie l etat d echec
		@param ech1 echiquier
		*/
    public boolean voirEchecEtMat(echiquier ech1){  	
    		for(int x = -7 ; x <=7 ; x++  ){
    			for(int y =-7 ; y<=7 ;y++){
    				for(int i = 0 ; i <=15  ; i++ ){
    				      if((ech1.pion[i][0].verifdeplacementEchec(x, y, ech1) == true  && ech1.pion[i][0].getIdC() == this.getIdC() )){
    				         return false ; 
    				      }				
    					}
    					for(int i = 16 ; i <=19  ; i++ ){
    					      if((ech1.fou[i][0].verifdeplacementEchec(x, y, ech1) == true  && ech1.fou[i][0].getIdC() == this.getIdC())){
    					         return false ; 
    					      }				
    						}
    					for(int i = 20 ; i <=23  ; i++ ){
    					      if((ech1.cavaliers[i][0].verifdeplacementEchec(x, y, ech1) == true  && ech1.cavaliers[i][0].getIdC() == this.getIdC() )){
    					         return false ; 
    					      }				
    						}
    					for(int i = 24 ; i <=27  ; i++ ){
    					      if((ech1.tour[i][0].verifdeplacementEchec(x, y, ech1) == true  && ech1.tour[i][0].getIdC() == this.getIdC())){
    					         return false ; 
    					      }				
    						}
    					for(int i =28  ; i <=29  ; i++ ){
    					      if((ech1.reine[i][0].verifdeplacementEchec(x, y, ech1) == true  &&  ech1.reine[i][0].getIdC() == this.getIdC() )){
    					         return false ; 
    					      }				
    					}
    					if(this.deplacementvalide(x, y, ech1) == true ){
    						return false ;
    					}
    			}
    		}
		      
    	return true;
    }
		
	    /**
		renvoie le valeur de la variable echec
		*/
	public int getEchec() {
		return echec;
	}
	
    /**
		*modifie la valeur de la variable echec
		@param echec 
		*/
	public void setEchec(int echec) {
		this.echec = echec;
	}
    /**
		*renvoie la valeur de echecetmath
		*/
	public int getEchecetmath() {
		return echecetmath;
	}
     /**
     *modifie la valeur de la variable echecetmath
		 *@param echecetmath
		*/
	public void setEchecetmath(int echecetmath) {
		this.echecetmath = echecetmath;
	}

	public static void main(String[] args) {
		// TODO Auto-generated method stub

	}

}
