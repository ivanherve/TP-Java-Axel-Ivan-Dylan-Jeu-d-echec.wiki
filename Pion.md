/**
 * 
 */
package echiquier;


public class pion extends piece {
      
	 private String nom ; /*le nom de la piece*/
	 private int idpiece ; /*id de la piece par exemple pion = 0 , fou = 1 et etc*/
	 private int idDeLaPiece ; /*id de la piece en elle meme*/
	 
	 /*construction d'un pion de base */
	public pion(int xP, int yP, int idC ,int idP , int iddlP) {
		super(xP,  yP ,  idC) ; 
		this.idpiece = idP ;
		this.nom = "pion" ;
		this.idDeLaPiece = iddlP ;
	}
  /*
  renvoie la valeur de nom
	 **/
	public String getNom() {
		return nom;
	}
  /*
  modifie la valeur de nom
	@param nom
	 **/
	public void setNom(String nom) {
		this.nom = nom;
	}
  /*
  renvoie la valeur de idpiece
	 **/
	public int getIdpiece() {
		return idpiece;
	}
  /*
  modifie la valeur de nom
	@param idpiece
	 **/
	public void setIdpiece(int idpiece) {
		this.idpiece = idpiece;
	}
  /*
  renvoie la valeur de idDeLaPiece
	 **/
	public int getIdDeLaPiece() {
		return idDeLaPiece;
	}
  /*
  modifie la valeur de idDeLaPiece
	@param idDeLaPiece
	 **/
	public void setIdDeLaPiece(int idDeLaPiece) {
		this.idDeLaPiece = idDeLaPiece;
	}
	
	  /*
  renvoie la position de la piece
	 **/
	public String position (){
		String c = "on a pour x = "+this.getxP() +"et pour y "+ this.getyP() ;
		return c ;
	}
	/*
	 * deplacement d'un pion blanche d'une seul case 
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * */
	public boolean deplacementvalideB1(int x , int y , echiquier ech1) {
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		/*verifie si c'est bon son tour et qu'il peux bouger*/
		if( joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false || this.isEnVie() ==  false )
		  { return false ;}
		/*verifie si le deplacement est bon pour faire une case*/
		if( x != 0 || y != 1 || this.getIdC() != 0)
		{return false ; }
		/*verifie pour tout les pieces si une se trouve pas en face , car le pion ne peux manger de face , il sera bloquer donc interdit de bouger*/
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
					 
					
		return true ;
	}
	
	
	/*
	 * deplacement d'un pion blanche de deux case 
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * */
	public boolean deplacementvalideB2(int x , int y , echiquier ech1) {
		/*verifie que la piece demarre bien des cases y = 1  car le pion ne faire une mouvement de y+2 que si il est sur sa ligne d'origine*/
		if(this.getyP() != 1 ){
			return false ;
		}
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if( joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false || this.isEnVie() ==  false )
		  { return false ;}
		if( x != 0 || y != 2 || this.getIdC() != 0)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		
		/*je fais à nouveau une recherche car la piece  ne doit pas sauté une piece qui se trouve à son y+1 */
		for(int i = 0 ; i <=15  ; i++ ){
		      if((ech1.pion[i][0].getxP() == this.getxP() + x && ech1.pion[i][0].getyP() == (this.getyP()+(y-1)) && ech1.pion[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y-1) && ech1.fou[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 20 ; i <=23  ; i++ ){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y-1) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y-1) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i =28  ; i <=29  ; i++ ){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y-1) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y-1) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
					 
					
		return true ;
	}
	/*
	*deplacement d'un pion noir de deux  case 
	*@parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	*@return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	*/
	public boolean deplacementvalideN2(int x , int y , echiquier ech1) {
		if(this.getyP() != 6 ){
			return false ;
		}
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if( joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false || this.isEnVie() ==  false )
		  { return false ;}
		if( x != 0 || y != -2 || this.getIdC() != 1)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		
		
		for(int i = 0 ; i <=15  ; i++ ){
		      if((ech1.pion[i][0].getxP() == this.getxP() + x && ech1.pion[i][0].getyP() == (this.getyP()+(y+1)) && ech1.pion[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y+1) && ech1.fou[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 20 ; i <=23  ; i++ ){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y+1) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y+1) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i =28  ; i <=29  ; i++ ){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y+1) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y+1) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
					 
					
		return true ;
	}
	
	
	
	/*
	 *deplacement d'un pion noir d'une seul case 
	 *@parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	*/
	public boolean deplacementvalideN1(int x , int y , echiquier ech1) {
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if(  joueur.getCompterebour()%2 != this.getIdC() || this.isPeuxBouger() == false || this.isEnVie() ==  false  )
		  { return false ;}
		if( x != 0 || y != -1 || this.getIdC() != 1)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
					 
					
		return true ;
	}
	
	
	
	/*
	 * deplacement d'un pion  (c'est une fonction qui gere les 4 deplacements  
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * */
	public boolean deplacementvalide(int x , int y , echiquier ech1){
		/*si une resort vrai , alors on peux effectue le deplacement*/
		if(deplacementvalideB1(x , y , ech1) == true || deplacementvalideN1(x , y , ech1) ==  true  || deplacementvalideN2(x , y , ech1)==  true || deplacementvalideB2(x , y , ech1) ==  true ){
			return true ;
		}
			
	    return false ;
	}
	
	
	
	
	/*
	 * 
	 * voir si un pion blanche  peux manger une autre piece  
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * 
	 * 
	 * */
	public boolean peutBManger(int x , int y , echiquier ech1){
		if (this.getxP()+ x <=7 || this.getxP() + x >= 0 || this.getyP() + y  >=0 || this.getyP() + y  <=7 )
		  {  if( joueur.getCompterebour()%2 == this.getIdC() && this.isPeuxBouger() == true && this.isEnVie() ==  true  ){ /* indique si c'est son tour*/
			   if(this.getIdC() == 0 && (x == -1||x == 1) && y == 1){
				  for(int i = 0 ; i <=15  ; i++ ){
					  if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y))&& ech1.pion[i][0].isEnVie() == true && ech1.pion[i][0].getIdC() != this.getIdC() ){
						  return true ;
				      }
				  }
				  for(int i = 16 ; i <=19  ; i++ ){
					  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y))&& ech1.fou[i][0].isEnVie() == true && ech1.fou[i][0].getIdC() != this.getIdC()  ){
						  return true ;
					  }

				  }
				  for(int i = 20 ; i <=23  ; i++ ){
					  if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y))&& ech1.cavaliers[i][0].isEnVie() == true && ech1.cavaliers[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  
				  for(int i = 24 ; i <=27  ; i++ ){
					  if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y))&& ech1.tour[i][0].isEnVie() == true && ech1.tour[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  for(int i = 28 ; i <=29  ; i++ ){
					  if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y))&& ech1.reine[i][0].isEnVie() == true && ech1.reine[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }
				  }

					  }
				  }
			    }
		     
		 
		
					
		return false ;
	}
	
	/*
	 * 
	 * voir si un pion noir  peux manger une autre piece  
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * 
	 * 
	 * */
	public boolean peutNManger(int x , int y , echiquier ech1){
		if (this.getxP()+ x <=7 || this.getxP() + x >= 0 || this.getyP() + y  >=0 || this.getyP() + y  <=7 )
		  {  if( joueur.getCompterebour()%2 == this.getIdC() && this.isPeuxBouger() == true && this.isEnVie() ==  true ){ /* indique si c'est son tour*/
			   if(this.getIdC() == 1 && (x == -1||x == 1) && y == -1){
				  for(int i = 0 ; i <=15  ; i++ ){
					  if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y))&& ech1.pion[i][0].isEnVie() == true && ech1.pion[i][0].getIdC() != this.getIdC() ){
						  return true ;
				      }
				  }
				  for(int i = 16 ; i <=19  ; i++ ){
					  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y))&& ech1.fou[i][0].isEnVie() == true && ech1.fou[i][0].getIdC() != this.getIdC()  ){
						  return true ;
					  }

				  }
				  for(int i = 20 ; i <=23  ; i++ ){
					  if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y))&& ech1.cavaliers[i][0].isEnVie() == true && ech1.cavaliers[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  
				  for(int i = 24 ; i <=27  ; i++ ){
					  if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y))&& ech1.tour[i][0].isEnVie() == true && ech1.tour[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  for(int i = 28 ; i <=29  ; i++ ){
					  if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y))&& ech1.reine[i][0].isEnVie() == true && ech1.reine[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }
				  }
				  
				  }
			    }
		     }
		 
		
					
		return false ;
	}
	/*
	 * 
	 * voir si un pion peux manger une autre piece  
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * 
	 * 
	 * */
	public boolean deplacementMvalide(int x , int y , echiquier ech1){
		if(peutNManger( x ,  y , ech1) == true || peutBManger(x , y ,ech1 ) ==  true  ){
			return true ;
		}
			
	    return false ;
	}
	/*
  modifie la valeur de nom
	@param x, y
	@param ech1 echiquier 
	 **/
	public void deplacement(int x , int y , echiquier ech1){
		
		if (this.deplacementMvalide(x, y, ech1) ==  true || this.deplacementvalide(x, y, ech1)){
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
			for(int m = -1 ; m<=1 ; m++ ){
				for(int j = -1 ; j<=1 ; j++){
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
	/**
		*met le roi en echec lorsqu'il est menacé
		*@param x, y la position en abcysse et en ordonée de la piece 
		*@param ech1 echiquier
		*/

	public boolean metEnEchec(int x , int y  ,echiquier ech1){
		if( x == 1 && y == 1 && this.getIdC() == 0){
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].getIdC() != this.getIdC() )){
			         return true  ; 
			      }				
		     }
		}
		if( x == -1 && y == 1 && this.getIdC() == 0){
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].getIdC() != this.getIdC() )){
			         return true  ; 
			      }				
		     }
		}
		if( x == 1 && y == -1 && this.getIdC() == 1){
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].getIdC() != this.getIdC() )){
			         return true  ; 
			      }				
		     }
		}
		if( x == -1 && y == -1 && this.getIdC() == 1){
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].getIdC() != this.getIdC() )){
			         return true  ; 
			      }				
		     }
		}
		return false ; 
	}
    
	
	public boolean simulationdep(int x , int y , echiquier ech1){
		if(this.SdeplacementvalideB1( x, y, ech1) == true || this.SdeplacementvalideB2(x, y, ech1)==true || this.SdeplacementvalideN1(x, y, ech1) == true 
				|| this.deplacementvalideN2(x, y, ech1) == true  || this.SpeutBManger( x, y, ech1) == true || this.SpeutNManger(x, y, ech1)== true ){
			return true ;
		}
		return false ;
	}
	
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
	*deplacement de la piece lorsque le roi est en echec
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
		
		/**
		*deplacement de la piece blanche d'une case
		@param x, y position de la piece
		@param ech1 echiquier
		*/
	public boolean SdeplacementvalideB1(int x , int y , echiquier ech1) {
		/*verifie si la piece sort pas du plateau*/
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		/*verifie si c'est bon son tour et qu'il peux bouger*/
		if( joueur.getCompterebour()%2 != this.getIdC()  || this.isEnVie() ==  false )
		  { return false ;}
		/*verifie si le deplacement est bon pour faire une case*/
		if( x != 0 || y != 1 || this.getIdC() != 0)
		{return false ; }
		/*verifie pour tout les pieces si une se trouve pas en face , car le pion ne peux manger de face , il sera bloquer donc interdit de bouger*/
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
					 
					
		return true ;
	}
	
	
	/*
	 * deplacement d'un pion blanche de deux case 
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * */
	public boolean SdeplacementvalideB2(int x , int y , echiquier ech1) {
		/*verifie que la piece demarre bien des cases y = 1  car le pion ne faire une mouvement de y+2 que si il est sur sa ligne d'origine*/
		if(this.getyP() != 1 ){
			return false ;
		}
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if( joueur.getCompterebour()%2 != this.getIdC()  || this.isEnVie() ==  false )
		  { return false ;}
		if( x != 0 || y != 2 || this.getIdC() != 0)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		
		/*je fais à nouveau une recherche car la piece  ne doit pas sauté une piece qui se trouve à son y+1 */
		for(int i = 0 ; i <=15  ; i++ ){
		      if((ech1.pion[i][0].getxP() == this.getxP() + x && ech1.pion[i][0].getyP() == (this.getyP()+(y-1)) && ech1.pion[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y-1) && ech1.fou[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 20 ; i <=23  ; i++ ){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y-1) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y-1) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i =28  ; i <=29  ; i++ ){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y-1) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y-1) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
					 
					
		return true ;
	}
	/*
	*deplacement d'un pion noir de deux  case 
	*@parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	*@return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	*/
	public boolean SdeplacementvalideN2(int x , int y , echiquier ech1) {
		if(this.getyP() != 6 ){
			return false ;
		}
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if( joueur.getCompterebour()%2 != this.getIdC()  || this.isEnVie() ==  false )
		  { return false ;}
		if( x != 0 || y != -2 || this.getIdC() != 1)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		
		
		for(int i = 0 ; i <=15  ; i++ ){
		      if((ech1.pion[i][0].getxP() == this.getxP() + x && ech1.pion[i][0].getyP() == (this.getyP()+(y+1)) && ech1.pion[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
			for(int i = 16 ; i <=19  ; i++ ){
			      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y+1) && ech1.fou[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 20 ; i <=23  ; i++ ){
			      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y+1) && ech1.cavaliers[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 24 ; i <=27  ; i++ ){
			      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y+1) && ech1.tour[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i =28  ; i <=29  ; i++ ){
			      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y+1) && ech1.reine[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
			for(int i = 30 ; i <=31  ; i++ ){
			      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y+1) && ech1.roi[i][0].isEnVie() ==  true )){
			         return false ; 
			      }				
				}
					 
					
		return true ;
	}
	
	
	
	/*
	 *deplacement d'un pion noir d'une seul case 
	 *@parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	*/
	public boolean SdeplacementvalideN1(int x , int y , echiquier ech1) {
		if (this.getxP()+ x > 7 || this.getxP() + x < 0 || this.getyP() + y  < 0 || this.getyP() + y  > 7 )
		  { return false ; } 
		if(  joueur.getCompterebour()%2 != this.getIdC()  || this.isEnVie() ==  false  )
		  { return false ;}
		if( x != 0 || y != -1 || this.getIdC() != 1)
		{return false ; }
		for(int i = 0 ; i <=15  ; i++ ){
	      if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y) && ech1.pion[i][0].isEnVie() ==  true )){
	         return false ; 
	      }				
		}
		for(int i = 16 ; i <=19  ; i++ ){
		      if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y) && ech1.fou[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 20 ; i <=23  ; i++ ){
		      if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y) && ech1.cavaliers[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 24 ; i <=27  ; i++ ){
		      if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y) && ech1.tour[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i =28  ; i <=29  ; i++ ){
		      if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y) && ech1.reine[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
		for(int i = 30 ; i <=31  ; i++ ){
		      if((ech1.roi[i][0].getxP() == this.getxP()+ x && ech1.roi[i][0].getyP() == (this.getyP()+y) && ech1.roi[i][0].isEnVie() ==  true )){
		         return false ; 
		      }				
			}
					 
					
		return true ;
	}
	
	/**
	*verifie si le pion blanc peut manger une autre piece 
	@param x, y 
	@param ech1 echiquier
	*/
	public boolean SpeutBManger(int x , int y , echiquier ech1){
		if (this.getxP()+ x <=7 || this.getxP() + x >= 0 || this.getyP() + y  >=0 || this.getyP() + y  <=7 )
		  {  if( joueur.getCompterebour()%2 == this.getIdC() && this.isPeuxBouger() == true && this.isEnVie() ==  true  ){ /* indique si c'est son tour*/
			   if(this.getIdC() == 0 && (x == -1||x == 1) && y == 1){
				  for(int i = 0 ; i <=15  ; i++ ){
					  if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y))&& ech1.pion[i][0].isEnVie() == true && ech1.pion[i][0].getIdC() != this.getIdC() ){
						  return true ;
				      }
				  }
				  for(int i = 16 ; i <=19  ; i++ ){
					  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y))&& ech1.fou[i][0].isEnVie() == true && ech1.fou[i][0].getIdC() != this.getIdC()  ){
						  return true ;
					  }

				  }
				  for(int i = 20 ; i <=23  ; i++ ){
					  if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y))&& ech1.cavaliers[i][0].isEnVie() == true && ech1.cavaliers[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  
				  for(int i = 24 ; i <=27  ; i++ ){
					  if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y))&& ech1.tour[i][0].isEnVie() == true && ech1.tour[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  for(int i = 28 ; i <=29  ; i++ ){
					  if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y))&& ech1.reine[i][0].isEnVie() == true && ech1.reine[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }
				  }

					  }
				  }
			    }
		     
		 
		
					
		return false ;
	}
	
	/*
	 * 
	 * voir si un pion noir  peux manger une autre piece  
	 * @parem : x (la position x qu'on veux deplace) , y (la position y qu'on veux déplacer ) , ech1 (sur qu'elle echiquier on doit deplacer la piece )
	 * @return true ou false , si le deplacement est valider par tout les parametre en jeux , le mouvement est accepter , sinon refusé
	 * 
	 * 
	 * 
	 * 
	 * 
	 * */
	public boolean SpeutNManger(int x , int y , echiquier ech1){
		if (this.getxP()+ x <=7 || this.getxP() + x >= 0 || this.getyP() + y  >=0 || this.getyP() + y  <=7 )
		  {  if( joueur.getCompterebour()%2 == this.getIdC() && this.isPeuxBouger() == true && this.isEnVie() ==  true ){ /* indique si c'est son tour*/
			   if(this.getIdC() == 1 && (x == -1||x == 1) && y == -1){
				  for(int i = 0 ; i <=15  ; i++ ){
					  if((ech1.pion[i][0].getxP() == this.getxP()+ x && ech1.pion[i][0].getyP() == (this.getyP()+y))&& ech1.pion[i][0].isEnVie() == true && ech1.pion[i][0].getIdC() != this.getIdC() ){
						  return true ;
				      }
				  }
				  for(int i = 16 ; i <=19  ; i++ ){
					  if((ech1.fou[i][0].getxP() == this.getxP()+ x && ech1.fou[i][0].getyP() == (this.getyP()+y))&& ech1.fou[i][0].isEnVie() == true && ech1.fou[i][0].getIdC() != this.getIdC()  ){
						  return true ;
					  }

				  }
				  for(int i = 20 ; i <=23  ; i++ ){
					  if((ech1.cavaliers[i][0].getxP() == this.getxP()+ x && ech1.cavaliers[i][0].getyP() == (this.getyP()+y))&& ech1.cavaliers[i][0].isEnVie() == true && ech1.cavaliers[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  
				  for(int i = 24 ; i <=27  ; i++ ){
					  if((ech1.tour[i][0].getxP() == this.getxP()+ x && ech1.tour[i][0].getyP() == (this.getyP()+y))&& ech1.tour[i][0].isEnVie() == true && ech1.tour[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }

				  }
				  for(int i = 28 ; i <=29  ; i++ ){
					  if((ech1.reine[i][0].getxP() == this.getxP()+ x && ech1.reine[i][0].getyP() == (this.getyP()+y))&& ech1.reine[i][0].isEnVie() == true && ech1.reine[i][0].getIdC() != this.getIdC() ){
						  return true ;
					  }
				  }
				  
				  }
			    }
		     }
		 
		
					
		return false ;
	}
	
}
