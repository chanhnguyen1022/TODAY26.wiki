/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/20.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package java.roseindia.dao;

import org.hibernate.mapping.Collection;
import org.springframework.dao.DataAccessException;
import org.springframework.orm.hibernate3.support.HibernateDaoSupport;

import roseindia.web.common.UsersList;

//Java Imports
import java.sql.*;
import java.util.ArrayList;

public class SpringHibernateDAOImpl extends HibernateDaoSupport implements
		SpringHibernateDAO {

	public boolean checkUserLogin(String strUserName, String strPassword)
			throws DataAccessException, SQLException {
		boolean valid = false;
		Connection conn = this.getSession().connection();
		// Write jdbc code to validate the user against database
		Statement smt = conn.createStatement();
		ResultSet rs;
		// write select query for checking password
		String query = "select id from login where loginid='" + strUserName
				+ "' and password='" + strPassword + "'";
		rs = smt.executeQuery(query);
		if (rs.next() == true) {
			valid = true;
		} else {
			valid = false;
		}
		smt.close();
		rs.close();
		conn.close();
		return valid;

	}
	public Collection getUsersList()throws DataAccessException,java.sql.SQLException{
		
		
		
		Connection conn = this.getSession().connection();
		
		//Write jdbc code 
		Statement smt = conn.createStatement();
		
		ResultSet rs=null;
		
		ArrayList list = new ArrayList();
	  	
		String query="SELECT id,loginid positionVacant FROM login";
		
		
		
		rs=smt.executeQuery(query);
		
		
		
		while(rs.next()){
			
			UsersList userslist =new UsersList();
			
			int jobid=rs.getInt("id");
			userslist.setId(jobid);
			
			String loginid=rs.getString("loginid");
			userslist.setLoginid(loginid);
					
		list.add(userslist);
	 
		}
		
		rs.close();
		smt.close();
		conn.close();
		return null;
	
		

	}

}
