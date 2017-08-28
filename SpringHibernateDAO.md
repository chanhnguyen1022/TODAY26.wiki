package java.roseindia.dao;

import org.hibernate.mapping.Collection;
import org.springframework.dao.DataAccessException;

public interface SpringHibernateDAO {

	/**
	 * Retrieve all <code>true</code>/<code>false</code> from the datastore.
	 * 
	 * @return a <code>true</code> or <code>fasel</code>.
	 */
	public boolean checkUserLogin(String strUserName, String strPassword)
			throws DataAccessException, java.sql.SQLException;
	public Collection getUsersList() throws DataAccessException,java.sql.SQLException;
}
